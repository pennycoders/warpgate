<script lang="ts">
    import {
        faCompress,
        faDownload,
        faExpand,
        faFile,
        faHardDrive,
        faMicrophone,
        faMicrophoneSlash,
        faVolumeHigh,
        faVolumeXmark,
        faXmark,
    } from '@fortawesome/free-solid-svg-icons'
    import { Button } from '@sveltestrap/sveltestrap'
    import {
        AUDIO_FRAME_KIND,
        DesktopAudioPlayer,
        decodeAudioFrame,
    } from 'common/desktopAudio'
    import {
        applyDesktopFrame,
        type DesktopFrame,
        decodeDesktopFrame,
        isIncrementalFrame,
        type PreparedFrame,
        type Rect,
    } from 'common/desktopCanvas'
    import { DesktopClipboard } from 'common/desktopClipboard'
    import {
        DesktopFiles,
        type DownloadProgress,
        downloadName,
        saveBlob,
    } from 'common/desktopFiles'
    import { codeToScancode } from 'common/desktopInput'
    import { DesktopMicrophone } from 'common/desktopMicrophone'
    import { stringifyError } from 'common/errors'
    import { handleReauthError } from 'common/reauth'
    import WebClientStatus from 'common/WebClientStatus.svelte'
    import { debounceTime, distinctUntilChanged, Subject } from 'rxjs'
    import { onDestroy, onMount } from 'svelte'
    import Fa from 'svelte-fa'
    import { loadTheme } from 'theme'
    import { api, ResponseError, type WebClientSessionInfo } from './lib/api'
    import {
        ReconnectingWebSocket,
        SocketState,
    } from './lib/ReconnectingWebSocket.svelte'
    import type { SessionPhase } from './lib/webClientSession'

    // Match both routes (start & viewer)
    interface Props {
        params: { sessionId?: string; targetId?: string }
    }
    let { params }: Props = $props()

    type ServerMessage =
        | ({ type: 'state' } & SessionPhase)
        | { type: 'resize'; width: number; height: number }
        | { type: 'raw_image'; rect: Rect; data: string }
        | { type: 'jpeg_image'; rect: Rect; data: string }
        | { type: 'copy_rect'; dst: Rect; src_x: number; src_y: number }
        | { type: 'cursor'; rect: Rect; data: string }
        | { type: 'clipboard'; text: string }
        | { type: 'bell' }
        | { type: 'features'; audio_playback: boolean; microphone: boolean }
        | {
              type: 'microphone_open'
              channels: number
              sample_rate: number
              frames_per_packet: number
          }
        | { type: 'microphone_close' }
        | { type: 'error'; message: string }

    // svelte-ignore state_referenced_locally
    let sessionId = $state(params.sessionId)

    let canvas: HTMLCanvasElement | undefined = $state()
    let canvasArea: HTMLDivElement | undefined = $state()
    // Gates the fade-in; set on the first painted batch.
    let painted = $state(false)
    // The whole client goes fullscreen, not just the canvas, so the toolbar (and the
    // disconnect button) stays reachable.
    let rootElement: HTMLDivElement | undefined = $state()
    let isFullscreen = $state(false)
    let ctx: CanvasRenderingContext2D | null = null
    let phase = $state<SessionPhase | null>(null)
    let notice: string | null = $state(null)
    let sessionNotFound = $state(false)
    let opening = $state(false)
    let sessionInfo = $state<WebClientSessionInfo | null>(null)
    // The target's sound: offered only when the target has it on, and silent until the
    // viewer turns it on, as browsers play sound only after a user gesture.
    let audioAvailable = $state(false)
    let audioOn = $state(false)
    const audioPlayer = new DesktopAudioPlayer()
    // The viewer's microphone: offered only when the target may record it, and captured
    // only while the viewer has it on; audio is sent only while the target records.
    let microphoneAvailable = $state(false)
    let microphoneOn = $state(false)
    let microphoneRecording = $state(false)
    const microphone = new DesktopMicrophone(frame => ws?.send(frame))

    // Framebuffer messages are queued off the WS thread and painted in a rAF loop so a
    // burst of updates (e.g. dragging a window) can never block the main thread. Beyond
    // this cap we drop the oldest incremental frames to stay near the live edge.
    const MAX_PENDING_FRAMES = 360
    let pendingFrames: PreparedFrame[] = []
    // Exactly one drain runs at a time, so `pendingFrames` is a true backlog rather than
    // an unbounded pile of in-flight decodes.
    let draining = false
    let rafHandle: number | null = null
    // Latest pointer position, flushed at most once per frame (mousemove fires far faster
    // than we need to forward); button presses/releases are sent immediately.
    let pendingPointer: { x: number; y: number; buttons: number } | null = null

    let ws = $state<ReconnectingWebSocket | undefined>()
    const connected = $derived(
        phase?.phase === 'connected' && ws?.state === SocketState.Connected,
    )

    function startStream() {
        if (!sessionId) {
            return
        }
        ws = new ReconnectingWebSocket({
            url: `wss://${location.host}/@warpgate/api/web-desktop/sessions/${sessionId}/stream`,
            // A reconnect is a new socket; the server forgets nothing, but tell it again
            // in case the session was re-created behind it.
            onOpen: () => {
                if (audioOn) {
                    send({ type: 'audio', enabled: true })
                }
            },
            onMessage: onWsMessage,
        })
        ws.connect()
    }

    function send(msg: unknown) {
        ws?.send(JSON.stringify(msg))
    }

    const clipboard = new DesktopClipboard(
        text => send({ type: 'clipboard', text }),
        (key, down) => send({ type: 'key_event', ...key, down }),
    )

    // Bumped by `files` on every change, so the template re-reads its plain fields.
    let filesVersion = $state(0)
    const files = new DesktopFiles(send, () => filesVersion++)
    const filesEnabled = $derived(filesVersion >= 0 && files.enabled)
    const remoteFiles = $derived(
        filesVersion >= 0 && files.remoteOffer
            ? files.remoteOffer.files
                  .map((file, index) => ({ file, index }))
                  .filter(({ file }) => !file.directory)
            : [],
    )
    const driveEnabled = $derived(
        filesVersion >= 0 && files.driveMaxBytes !== null,
    )
    const driveFiles = $derived(filesVersion >= 0 ? files.driveFiles : [])
    let driveOpen = $state(false)
    let uploading = $state<{ name: string; sent: number; size: number } | null>(
        null,
    )
    let driveInput: HTMLInputElement | undefined = $state()

    async function uploadToDrive(list: FileList | null | undefined) {
        const picked = Array.from(list ?? [])
        for (const file of picked) {
            uploading = { name: file.name, sent: 0, size: file.size }
            const stored = await files.uploadToDrive(file, sent => {
                uploading = { name: file.name, sent, size: file.size }
            })
            if (!stored) {
                filesNotice = `${file.name} was not stored on the Uploads drive`
            }
        }
        uploading = null
        if (driveInput) {
            driveInput.value = ''
        }
    }

    let filesOpen = $state(false)
    let filesNotice: string | null = $state(null)
    let download = $state<DownloadProgress | null>(null)

    function offerFiles(list: FileList | null | undefined): boolean {
        const picked = Array.from(list ?? [])
        if (!filesEnabled || picked.length === 0) {
            return false
        }
        const offered = files.offer(picked)
        const skipped = picked.length - offered.length
        filesNotice =
            offered.length === 0
                ? 'Too large to copy to the remote'
                : `${offered.length} file(s) on the remote clipboard` +
                  (skipped > 0 ? `, ${skipped} too large` : '')
        return offered.length > 0
    }

    async function downloadFile(index: number) {
        const offer = files.remoteOffer
        if (!offer || download) {
            return
        }
        const file = offer.files[index]
        if (!file) {
            return
        }
        download = { path: file.path, received: 0, size: file.size }
        try {
            const blob = await files.fetch(offer, index, p => (download = p))
            saveBlob(blob, downloadName(file.path))
        } catch (e) {
            filesNotice = await stringifyError(e)
        } finally {
            download = null
        }
    }

    function formatSize(bytes: number): string {
        const units = ['B', 'KiB', 'MiB', 'GiB']
        let value = bytes
        let unit = 0
        while (value >= 1024 && unit < units.length - 1) {
            value /= 1024
            unit++
        }
        return `${unit === 0 ? value : value.toFixed(1)} ${units[unit]}`
    }

    function onDragOver(e: DragEvent) {
        if (
            (filesEnabled || driveEnabled) &&
            e.dataTransfer?.types.includes('Files')
        ) {
            e.preventDefault()
            e.dataTransfer.dropEffect = 'copy'
        }
    }

    // A drop can't land on the remote desktop directly, so the files go on the remote
    // clipboard and the user pastes them where they want them.
    function onDrop(e: DragEvent) {
        if (!filesEnabled) {
            // Without the clipboard, a drop goes to the Uploads drive.
            if (driveEnabled) {
                e.preventDefault()
                void uploadToDrive(e.dataTransfer?.files)
            }
            return
        }
        e.preventDefault()
        if (offerFiles(e.dataTransfer?.files)) {
            filesNotice += ' — paste them on the remote'
        }
    }

    function viewportSize(): { width: number; height: number } | null {
        const width = Math.floor(canvasArea?.clientWidth ?? window.innerWidth)
        const height = Math.floor(
            canvasArea?.clientHeight ?? window.innerHeight,
        )
        if (width < 1 || height < 1) {
            return null
        }
        return { width, height }
    }

    interface ViewportSize {
        width: number
        height: number
    }
    // Debounce since every resize is an RDP reactivation
    const resizeRequests = new Subject<ViewportSize>()

    function sendResize(size: ViewportSize) {
        if (!connected) {
            return
        }
        send({ type: 'resize', ...size })
    }

    const resizeSubscription = resizeRequests
        .pipe(
            debounceTime(300),
            distinctUntilChanged(
                (a, b) => a.width === b.width && a.height === b.height,
            ),
        )
        .subscribe(sendResize)

    // Pixel frames arrive as binary (see the backend's `ws_payload`); control messages
    // (connection state, resize, copy-rect, clipboard, error) arrive as JSON text.
    function onWsMessage(data: string | ArrayBuffer) {
        if (!ws) {
            return
        }
        if (typeof data !== 'string') {
            if (
                data.byteLength > 0 &&
                new DataView(data).getUint8(0) === AUDIO_FRAME_KIND
            ) {
                const block = decodeAudioFrame(data)
                if (block && audioOn) {
                    audioPlayer.play(block)
                }
                return
            }
            const frame = decodeBinaryFrame(data)
            if (frame) {
                queueFrame(frame)
            }
            return
        }
        const msg = JSON.parse(data) as ServerMessage
        if (files.onMessage(msg)) {
            return
        }
        switch (msg.type) {
            case 'state':
                phase = msg
                if (msg.phase === 'connected') {
                    const size = viewportSize()
                    if (size) {
                        sendResize(size)
                    }
                }
                if (msg.phase === 'closed') {
                    ws.close()
                }
                break
            case 'clipboard':
                clipboard.onRemoteCopy(msg.text)
                break
            case 'bell':
                break
            case 'features':
                audioAvailable = msg.audio_playback
                microphoneAvailable = msg.microphone
                break
            case 'microphone_open':
                microphoneRecording = true
                microphone.setFormat({
                    channels: msg.channels,
                    sampleRate: msg.sample_rate,
                    framesPerPacket: msg.frames_per_packet,
                })
                break
            case 'microphone_close':
                microphoneRecording = false
                microphone.setFormat(null)
                break
            case 'error':
                notice = msg.message
                break
            default:
                queueFrame(msg)
        }
    }

    // `[kind: u8][x,y,w,h: u16 LE][pixels…]` — the compact binary framing sent for pixels.
    function decodeBinaryFrame(buf: ArrayBuffer): DesktopFrame | null {
        if (buf.byteLength < 9) {
            return null
        }
        const view = new DataView(buf)
        const rect = {
            x: view.getUint16(1, true),
            y: view.getUint16(3, true),
            width: view.getUint16(5, true),
            height: view.getUint16(7, true),
        }
        const data = new Uint8Array(buf, 9)
        switch (view.getUint8(0)) {
            case 1:
                return { type: 'raw_image', rect, data }
            case 2:
                return { type: 'jpeg_image', rect, data }
            case 3:
                // Cursor sprites aren't composited onto the canvas.
                return null
            case 4:
                // Full-canvas base image sent on attach; never shed from the queue.
                return { type: 'png_image', rect, data, keyframe: true }
            case 5:
                // Lossless resend of a region that stopped changing.
                return { type: 'png_image', rect, data }
            default:
                return null
        }
    }

    // Queue a framebuffer message for the next paint. When we fall behind, shed the
    // oldest droppable frame so the backlog (and per-frame work) stays bounded; structural
    // frames (resize / keyframes) are kept.
    function queueFrame(frame: DesktopFrame) {
        pendingFrames.push(decodeDesktopFrame(frame))
        if (pendingFrames.length > MAX_PENDING_FRAMES) {
            const idx = pendingFrames.findIndex(isIncrementalFrame)
            const [dropped] = pendingFrames.splice(idx === -1 ? 0 : idx, 1)
            // Its decode is already running; nothing else will free the bitmap.
            void dropped?.bitmap?.then(bitmap => bitmap?.close())
        }
    }

    // Paint queued frames. Ordering is owned by applyDesktopFrame; awaiting here keeps
    // the backlog honest so shedding in queueFrame measures real lag, and costs no
    // throughput since decodes were started at arrival. A burst can span several frames.
    async function drain() {
        if (draining || !canvas || !ctx) {
            return
        }
        draining = true
        try {
            // Only what had arrived when this drain started: whatever lands mid-drain is
            // the next frame's work, so a backgrounded tab (no rAF) backs up and sheds
            // instead of painting a surface nobody is looking at.
            for (let budget = pendingFrames.length; budget > 0; budget--) {
                const frame = pendingFrames.shift()
                if (!frame) {
                    break
                }
                await applyDesktopFrame(canvas, ctx, frame)
                // Reveal only once there's something to show, so the canvas fades in with
                // the first real content instead of flashing an empty surface.
                if (
                    frame.type === 'raw_image' ||
                    frame.type === 'png_image' ||
                    frame.type === 'jpeg_image'
                ) {
                    painted = true
                }
            }
        } finally {
            draining = false
        }
    }

    // Single rAF loop: keep the painter fed, then forward the latest pointer.
    function tick() {
        void drain()
        if (pendingPointer) {
            send({ type: 'pointer_event', ...pendingPointer })
            pendingPointer = null
        }
        rafHandle = requestAnimationFrame(tick)
    }

    async function toggleAudio() {
        if (audioOn) {
            audioOn = false
            audioPlayer.stop()
            send({ type: 'audio', enabled: false })
            return
        }
        try {
            await audioPlayer.start()
        } catch (e) {
            notice = `Could not play sound: ${await stringifyError(e)}`
            return
        }
        audioOn = true
        send({ type: 'audio', enabled: true })
    }

    async function toggleMicrophone() {
        if (microphoneOn) {
            microphoneOn = false
            microphone.disable()
            return
        }
        try {
            await microphone.enable()
        } catch (e) {
            notice = `Could not use the microphone: ${await stringifyError(e)}`
            return
        }
        microphoneOn = true
    }

    function toggleFullscreen() {
        if (document.fullscreenElement) {
            void document.exitFullscreen()
        } else {
            void rootElement?.requestFullscreen()
        }
    }

    // RFB button mask: bit0=left, bit1=middle, bit2=right
    function rfbButtons(e: MouseEvent): number {
        let mask = 0
        if (e.buttons & 1) {
            mask |= 1
        }
        if (e.buttons & 4) {
            mask |= 2
        }
        if (e.buttons & 2) {
            mask |= 4
        }
        return mask
    }

    function canvasCoords(e: MouseEvent): { x: number; y: number } {
        if (!canvas) {
            return { x: 0, y: 0 }
        }
        const r = canvas.getBoundingClientRect()
        const x = Math.round((e.clientX - r.left) * (canvas.width / r.width))
        const y = Math.round((e.clientY - r.top) * (canvas.height / r.height))
        return { x: Math.max(0, x), y: Math.max(0, y) }
    }

    // Coalesce high-frequency moves: keep only the latest, forwarded once per frame by `tick`.
    function onPointerMove(e: MouseEvent) {
        const { x, y } = canvasCoords(e)
        pendingPointer = { x, y, buttons: rfbButtons(e) }
    }

    // Button transitions must not be delayed or coalesced away, so send them immediately.
    function onPointerButton(e: MouseEvent) {
        clipboard.flush()
        const { x, y } = canvasCoords(e)
        pendingPointer = null
        send({ type: 'pointer_event', x, y, buttons: rfbButtons(e) })
    }

    function onWheel(e: WheelEvent) {
        e.preventDefault()
        const { x, y } = canvasCoords(e)
        // delta is a signed notch count: positive = up / right.
        if (e.deltaY !== 0) {
            send({
                type: 'wheel_event',
                x,
                y,
                vertical: true,
                delta: e.deltaY < 0 ? 1 : -1,
            })
        }
        if (e.deltaX !== 0) {
            send({
                type: 'wheel_event',
                x,
                y,
                vertical: false,
                delta: e.deltaX > 0 ? 1 : -1,
            })
        }
    }

    // Map a KeyboardEvent to an X11 keysym.
    function keysym(e: KeyboardEvent): number | null {
        const special: Record<string, number> = {
            Backspace: 0xff08,
            Tab: 0xff09,
            Enter: 0xff0d,
            Escape: 0xff1b,
            Delete: 0xffff,
            Home: 0xff50,
            ArrowLeft: 0xff51,
            ArrowUp: 0xff52,
            ArrowRight: 0xff53,
            ArrowDown: 0xff54,
            PageUp: 0xff55,
            PageDown: 0xff56,
            End: 0xff57,
            Insert: 0xff63,
            Shift: 0xffe1,
            Control: 0xffe3,
            Alt: 0xffe9,
            Meta: 0xffeb,
            CapsLock: 0xffe5,
            ' ': 0x0020,
        }
        const specialKey = special[e.key]
        if (specialKey) {
            return specialKey
        }
        if (
            e.key.startsWith('F') &&
            e.key.length <= 3 &&
            !Number.isNaN(Number(e.key.slice(1)))
        ) {
            return 0xffbe + (Number(e.key.slice(1)) - 1) // F1 = 0xffbe
        }
        if (e.key.length === 1) {
            // Latin-1 / ASCII keysyms equal the code point
            return e.key.charCodeAt(0)
        }
        return null
    }

    interface ForwardedKey {
        keysym: number | null
        scancode: number | null
        extended: boolean
    }

    const heldKeys = new Map<string, ForwardedKey>()

    // RDP uses scancodes and VNC uses the keysym since RFB has no scancodes
    function onKey(e: KeyboardEvent, down: boolean) {
        clipboard.onKey(e, down)
        // The paste combo is left alone so the browser still fires its own `paste`,
        // which is the only way to read the clipboard without a permission prompt.
        // `onPaste` replays the keystroke.
        if (clipboard.isPasteCombo(e)) {
            return
        }
        const ks = keysym(e)
        const scancode = codeToScancode(e.code)
        if (ks === null && !scancode) {
            return
        }
        e.preventDefault()
        let key: ForwardedKey = {
            keysym: ks,
            scancode: scancode?.code ?? null,
            extended: scancode?.extended ?? false,
        }
        if (down) {
            heldKeys.set(e.code, key)
        } else {
            // Letting go of Shift first changes the keysym this key resolves
            // to, and the target would keep holding the one it was sent.
            key = heldKeys.get(e.code) ?? key
            heldKeys.delete(e.code)
        }
        send({ type: 'key_event', ...key, down })
    }

    function releaseHeldKeys() {
        for (const key of heldKeys.values()) {
            send({ type: 'key_event', ...key, down: false })
        }
        heldKeys.clear()
        clipboard.onBlur()
    }

    function onPaste(e: ClipboardEvent) {
        if (!connected) {
            return
        }
        // Files ride ahead of the replayed Ctrl+V, like text, so the target already holds
        // them when the paste arrives.
        offerFiles(e.clipboardData?.files)
        clipboard.onPaste(e)
    }

    async function disconnect() {
        releaseHeldKeys()
        ws?.close()
        if (sessionId) {
            try {
                await api.deleteWebDesktopSession({ sessionId })
            } catch {
                // ignore
            }
        }
        window.close()
    }

    async function startSession(targetId: string): Promise<void> {
        const size = viewportSize()
        const { sessionId: id } = await api.createWebDesktopSession({
            createWebDesktopSessionBody: {
                targetId,
                width: size?.width,
                height: size?.height,
            },
        })
        sessionId = id
        history.replaceState(history.state, '', `#/web-desktop/${id}`)
    }

    let resizeObserver: ResizeObserver | undefined

    onMount(async () => {
        if (canvas) {
            // Every tile is opaque (the backends force alpha to 255), so skip blending.
            ctx = canvas.getContext('2d', { alpha: false })
        }
        if (canvasArea) {
            resizeObserver = new ResizeObserver(() => {
                const size = viewportSize()
                if (size) {
                    resizeRequests.next(size)
                }
            })
            resizeObserver.observe(canvasArea)
        }
        rafHandle = requestAnimationFrame(tick)
        try {
            if (!sessionId && params.targetId) {
                opening = true
                try {
                    await startSession(params.targetId)
                } finally {
                    opening = false
                }
            }
            if (!sessionId) {
                sessionNotFound = true
                return
            }
            sessionInfo = await api.getWebDesktopSession({ sessionId })
        } catch (e) {
            if (await handleReauthError(e)) {
                return
            }
            notice = await stringifyError(e)
            if (e instanceof ResponseError && e.response.status === 404) {
                sessionNotFound = true
            }
            return
        }
        startStream()
    })

    const originalTitle = document.title
    $effect(() => {
        const targetName = sessionInfo?.targetName
        if (targetName) {
            document.title = `${targetName} - ${originalTitle}`
        }
    })

    onDestroy(() => {
        files.abort()
        ws?.close()
        resizeObserver?.disconnect()
        resizeSubscription.unsubscribe()
        audioPlayer.stop()
        microphone.disable()
        if (rafHandle !== null) {
            cancelAnimationFrame(rafHandle)
        }
    })

    loadTheme('dark')
</script>

<svelte:window
    onkeydown={e => onKey(e, true)}
    onkeyup={e => onKey(e, false)}
    onpaste={onPaste}
    onblur={releaseHeldKeys}
/>
<!-- Tracked via the event rather than a local toggle, so leaving fullscreen with Esc
     (which fires no click) still updates the button. -->
<svelte:document
    onfullscreenchange={() => (isFullscreen = !!document.fullscreenElement)}
/>

<div class="desktop-web-client d-flex flex-column" bind:this={rootElement}>
    <div class="toolbar d-flex align-items-center gap-2 p-2">
        <span class="me-auto text-muted small"
            >{sessionInfo?.targetName ?? ''}</span
        >
        {#if !opening}
            <div class="me-3">
                <WebClientStatus
                    {phase}
                    socket={ws}
                    {sessionNotFound}
                    {notice}
                />
            </div>
        {/if}
        {#if microphoneAvailable}
            <button
                type="button"
                class="btn btn-link"
                class:text-danger={microphoneOn && microphoneRecording}
                title={microphoneOn
                    ? microphoneRecording
                        ? 'Microphone on, the target is recording'
                        : 'Microphone on'
                    : 'Use the microphone'}
                aria-pressed={microphoneOn}
                onclick={toggleMicrophone}
            >
                <Fa icon={microphoneOn ? faMicrophone : faMicrophoneSlash} fw />
            </button>
        {/if}
        {#if audioAvailable}
            <button
                type="button"
                class="btn btn-link"
                title={audioOn ? 'Mute sound' : 'Play sound'}
                aria-pressed={audioOn}
                onclick={toggleAudio}
            >
                <Fa icon={audioOn ? faVolumeHigh : faVolumeXmark} fw />
            </button>
        {/if}
        {#if filesNotice}
            <span class="text-muted small">{filesNotice}</span>
        {/if}
        {#if driveEnabled}
            <button
                type="button"
                class="btn btn-link"
                title="Files on the remote's Uploads drive"
                onclick={() => (driveOpen = !driveOpen)}
            >
                <Fa icon={faHardDrive} fw />
            </button>
        {/if}
        {#if filesEnabled}
            <button
                type="button"
                class="btn btn-link"
                title="Files copied on the remote"
                disabled={remoteFiles.length === 0}
                onclick={() => (filesOpen = !filesOpen)}
            >
                <Fa icon={faFile} fw />
                {#if remoteFiles.length}
                    <span class="small">{remoteFiles.length}</span>
                {/if}
            </button>
        {/if}
        <button
            type="button"
            class="btn btn-link"
            title={isFullscreen ? 'Exit fullscreen' : 'Fullscreen'}
            onclick={toggleFullscreen}
        >
            <Fa icon={isFullscreen ? faCompress : faExpand} fw />
        </button>
        <Button color="danger" size="sm" onclick={disconnect}>
            Disconnect
        </Button>
    </div>

    {#if driveOpen && driveEnabled}
        <div class="files-panel small p-2">
            <div class="d-flex align-items-center gap-2 mb-1">
                <span class="me-auto text-muted"
                    >Uploads drive on the remote (read-only there)</span
                >
                <button
                    type="button"
                    class="btn btn-sm btn-outline-secondary"
                    disabled={!!uploading}
                    onclick={() => driveInput?.click()}
                >
                    Upload files
                </button>
                <input
                    bind:this={driveInput}
                    type="file"
                    multiple
                    hidden
                    onchange={e => uploadToDrive(e.currentTarget.files)}
                >
            </div>
            {#each driveFiles as file (file.id)}
                <div class="d-flex align-items-center gap-2">
                    <span class="me-auto text-truncate" title={file.name}
                        >{file.name}</span
                    >
                    <span class="text-muted">{formatSize(file.size)}</span>
                    <button
                        type="button"
                        class="btn btn-link btn-sm"
                        title="Remove from the drive"
                        onclick={() => files.removeFromDrive(file.id)}
                    >
                        <Fa icon={faXmark} fw />
                    </button>
                </div>
            {/each}
            {#if uploading}
                <div class="text-truncate">{uploading.name}</div>
                <progress
                    class="w-100"
                    max={uploading.size}
                    value={uploading.sent}
                ></progress>
            {/if}
        </div>
    {/if}

    {#if filesOpen && remoteFiles.length}
        <div class="files-panel small p-2">
            {#each remoteFiles as { file, index } (index)}
                <div class="d-flex align-items-center gap-2">
                    <span class="me-auto text-truncate" title={file.path}
                        >{file.path}</span
                    >
                    <span class="text-muted">{formatSize(file.size)}</span>
                    <button
                        type="button"
                        class="btn btn-link btn-sm"
                        title="Download"
                        disabled={!!download}
                        onclick={() => downloadFile(index)}
                    >
                        <Fa icon={faDownload} fw />
                    </button>
                </div>
            {/each}
            {#if download}
                <progress
                    class="w-100"
                    max={download.size}
                    value={download.received}
                ></progress>
            {/if}
        </div>
    {/if}

    <div
        bind:this={canvasArea}
        class="canvas-area flex-grow-1 d-flex align-items-center justify-content-center"
        role="application"
        aria-label="Remote desktop"
        ondragover={onDragOver}
        ondrop={onDrop}
    >
        <canvas
            bind:this={canvas}
            class:painted
            tabindex="0"
            onmousemove={onPointerMove}
            onmousedown={onPointerButton}
            onmouseup={onPointerButton}
            onwheel={onWheel}
            oncontextmenu={e => e.preventDefault()}
        ></canvas>
    </div>
</div>

<style lang="scss">
    :global(body) {
        margin: 0;
        overflow: hidden;
    }

    .desktop-web-client {
        height: 100vh;
        background: black;
    }

    .toolbar {
        flex-shrink: 0;
        margin: 10px;
        background: black;
        border-radius: 10px;
    }

    .canvas-area {
        overflow: auto;
    }

    .files-panel {
        flex-shrink: 0;
        margin: 0 10px 10px;
        max-height: 30vh;
        overflow: auto;
        background: black;
        border-radius: 10px;
    }

    canvas {
        image-rendering: pixelated;
        max-width: 100%;
        max-height: 100%;
        outline: none;

        // Hidden until the first frame is painted, so the desktop eases in instead of
        // snapping from a blank surface.
        opacity: 0;
        transition: opacity 0.5s ease-in-out;

        &.painted {
            opacity: 1;
        }
    }
</style>
