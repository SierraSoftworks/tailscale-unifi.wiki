## Configuration

tailscale-unifi is configured through `/data/tailscale/tailscale-env`. The file lives on `/data`, so it survives reboots, firmware updates, `manage.sh update`, and package upgrades. Re-running `install.sh` keeps your existing file and appends only the settings a new release introduces.

After changing this file, apply it with:

```sh
/data/tailscale/manage.sh install!
```

`install!` rewrites `/etc/default/tailscaled` from your settings and restarts `tailscaled`, so no separate restart is needed.

> [!NOTE]
> Plain `manage.sh install` exits early when `tailscaled` is already running, so configuration changes only take effect with `install!`.

### Default file

```sh
PORT="41641"
TAILSCALED_FLAGS=""
TAILSCALE_FLAGS=""
TAILSCALE_AUTOUPDATE="true"
TAILSCALE_CHANNEL="stable"
TAILSCALE_ADVISORIES="true"
```

On devices without `/dev/net/tun` (the NVR and NAS families), the installer adds `--tun userspace-networking` to `TAILSCALED_FLAGS` automatically.

### Settings

| Setting                | Default  | Description                                                                                                                                                                                                  |
| ---------------------- | -------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `PORT`                 | `41641`  | UDP port `tailscaled` listens on for peer connections.                                                                                                                                                       |
| `TAILSCALED_FLAGS`     | empty    | Extra flags passed to the `tailscaled` daemon, for example `--tun userspace-networking`. The package always adds `--state /data/tailscale/tailscaled.state` so your node identity survives firmware updates. |
| `TAILSCALE_FLAGS`      | empty    | Reserved. The scripts don't currently read it; configure the client with `tailscale up` or `tailscale set` instead.                                                                                          |
| `TAILSCALE_AUTOUPDATE` | `true`   | When `true`, Tailscale is updated to the latest version on the selected channel shortly after boot and once a day. Set to `false` to stay on the installed version.                                          |
| `TAILSCALE_CHANNEL`    | `stable` | Tailscale release channel to install and update from: `stable` or `unstable`.                                                                                                                                |
| `TAILSCALE_ADVISORIES` | `true`   | When `true`, the installer and `manage.sh status` print a `NOTICE:` for hardware with known issues. Notices never change your configuration. Set to `false` to silence them.                                 |

### Environment variables for tailscaled

Add any `TS_` environment variables to `/data/tailscale/tailscale-env`, one per line. For example, the setting used in [Slow TCP throughput on Cloud Gateway devices](Troubleshooting#slow-tcp-throughput-on-cloud-gateway-devices):

```sh
TS_TUN_DISABLE_TCP_GRO=1
```

Then run `/data/tailscale/manage.sh install!`. The installer replaces the managed environment section in `/etc/default/tailscaled`. It removes or overwrites any existing `TS_*` entries there, so always set them in `tailscale-env` rather than editing `/etc/default/tailscaled` directly. Removing a `TS_` entry from `tailscale-env` and running the installer again also removes it from the managed section.

### Installer overrides

`install.sh` also reads these environment variables. Set them on the `sh` side of the pipe:

```sh
curl -sSLq https://raw.githubusercontent.com/SierraSoftworks/tailscale-unifi/main/install.sh | TAILSCALED_FLAGS="--tun userspace-networking" sh
```

| Variable            | Description                                                                                                                                                      |
| ------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `TAILSCALED_FLAGS`  | Replaces the `TAILSCALED_FLAGS` line in `tailscale-env` with this value, instead of keeping the existing one or detecting it automatically.                      |
| `TAILSCALE_VERSION` | Installs this Tailscale version instead of the latest one on the selected channel. With `TAILSCALE_AUTOUPDATE="true"`, the next daily check will update past it. |
