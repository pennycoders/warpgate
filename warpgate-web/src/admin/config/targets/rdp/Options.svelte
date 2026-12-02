<script lang="ts">
    import { FormGroup, Input } from '@sveltestrap/sveltestrap'
    import {
        RdpTargetCompression,
        RdpTlsSecurity,
        type TargetOptionsTargetRdpOptions,
    } from 'admin/lib/api'
    import HelpText from 'admin/lib/HelpText.svelte'
    import Section from 'admin/lib/Section.svelte'
    import SecretRefInput from 'common/SecretRefInput.svelte'

    interface Props {
        id: string
        name: string
        options: TargetOptionsTargetRdpOptions
    }

    let { id, name, options = $bindable() }: Props = $props()
</script>

<Section title="Connection" id="connection">
    <div class="row">
        <div class="col-8">
            <FormGroup floating label="Target host">
                <input class="form-control" bind:value={options.host}>
            </FormGroup>
        </div>
        <div class="col-4">
            <FormGroup floating label="Target port">
                <input
                    class="form-control"
                    type="number"
                    bind:value={options.port}
                    min="1"
                    max="65535"
                    step="1"
                >
            </FormGroup>
        </div>
    </div>
</Section>

<Section title="Authentication" id="authentication">
    <FormGroup floating label="Username">
        <input class="form-control" bind:value={options.username}>
    </FormGroup>

    <FormGroup floating label="Domain (optional)">
        <input class="form-control" bind:value={options.domain}>
    </FormGroup>

    <FormGroup floating label="Kerberos KDC URL (optional)">
        <input
            class="form-control"
            bind:value={options.kdcUrl}
            placeholder="tcp://dc.example.com:88"
            pattern="(tcp|udp|https?)://.+"
            maxlength="2048"
        >
    </FormGroup>
    <HelpText>
        Enables Kerberos authentication (required for Protected Users).
        <code>tcp://</code>, <code>udp://</code> or a KDC proxy
        <code>https://</code>
        URL. Kerberos authentication requires that you use a DNS name for the
        target address.
    </HelpText>

    {#if options.auth.kind === 'Password'}
        <SecretRefInput
            bind:value={options.auth.password}
            inlineLabel="Password"
            intendedUsage={{
                kind: 'Target',
                id,
                name,
            }}
        />
    {/if}

    <Input
        type="switch"
        label="Interactive logon"
        bind:checked={options.interactiveLogon}
    />
    <HelpText>
        Shows the target's sign-in screen instead of logging on automatically.
        The credentials above are still used for network-level authentication.
    </HelpText>
</Section>

<Section title="TLS" id="tls">
    <FormGroup floating label="Security level">
        <Input type="select" bind:value={options.tlsSecurity}>
            <option value={RdpTlsSecurity.Tls12}>
                Windows 2016 / 10+ (TLS 1.2)
            </option>
            <option value={RdpTlsSecurity.Tls12WithLegacyCiphers}>
                Windows 2012 / 8+ (TLS 1.2 with legacy ciphers)
            </option>
            <option value={RdpTlsSecurity.Tls10Unsafe}>
                Windows 2008 R2 or older (TLS 1.0 with unsafe ciphers)
            </option>
        </Input>
    </FormGroup>

    <Input
        type="switch"
        label="Verify certificate"
        bind:checked={options.verifyTls}
    />
    <HelpText>
        Typically, RDP servers use self-signed certificates, so this is off by
        default.
    </HelpText>
</Section>

<Section title="Quality" id="quality">
    <FormGroup floating label="Compression between Warpgate and target">
        <Input type="select" bind:value={options.compression}>
            <option value={RdpTargetCompression.Lossless}>Lossless</option>
            <option value={RdpTargetCompression.Remotefx}>RemoteFX</option>
            <option value={RdpTargetCompression.GraphicsPipeline}>
                Graphics pipeline (experimental)
            </option>
        </Input>
    </FormGroup>
    <HelpText>
        If Warpgate and the RDP server are in the same network, lossless
        compression will significantly improve image quality, even if the client
        is connecting remotely. GNOME Remote Desktop and KDE KRDP require the
        graphics pipeline.
    </HelpText>
</Section>

<h4 class="mt-4">Sound</h4>
<Input
    type="switch"
    label="Play the target's sound"
    bind:checked={options.audioPlayback}
/>
<HelpText>
    Plays sound from the target in native RDP clients, and in the web client
    once the viewer turns sound on.
</HelpText>
<Input
    type="switch"
    label="Let the target use the viewer's microphone"
    bind:checked={options.microphone}
/>
<HelpText>
    Lets the target record from the viewer's microphone in native RDP clients
    that redirect it, and in the web client once the viewer turns the microphone
    on.
</HelpText>

<h4 class="mt-4">Clipboard</h4>
<Input
    type="switch"
    label="Copy and paste files"
    bind:checked={options.clipboardFiles}
/>
<HelpText>
    Lets files cross the clipboard in both directions, for native RDP clients
    and the browser. Warpgate relays every byte itself and logs each file's name
    and size with the session; the contents are not recorded.
</HelpText>
{#if options.clipboardFiles}
    <FormGroup floating label="Size limit per copy (MiB)">
        <input
            class="form-control"
            type="number"
            bind:value={options.clipboardFilesMaxMb}
            min="1"
            max="65536"
            step="1"
        >
    </FormGroup>
{/if}

<h4 class="mt-4">Drives</h4>
<Input
    type="switch"
    label="Drive redirection"
    bind:checked={options.driveRedirection}
/>
<HelpText>
    Native RDP clients' redirected drives appear on the target, relayed by
    Warpgate. In the browser, the target gets an Uploads drive holding files the
    user uploads during the session. Each file read or written is logged with
    the session.
</HelpText>
{#if options.driveRedirection}
    <Input
        type="switch"
        label="Read-only"
        bind:checked={options.driveReadOnly}
    />
    <HelpText>
        The target can open and read files on redirected drives but not create,
        change or delete them. The browser's Uploads drive is always read-only.
    </HelpText>
    <FormGroup floating label="Uploads drive capacity (MiB)">
        <input
            class="form-control"
            type="number"
            bind:value={options.driveUploadsMaxMb}
            min="1"
            max="65536"
            step="1"
        >
    </FormGroup>
{/if}
