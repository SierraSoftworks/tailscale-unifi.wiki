## Management

### manage.sh commands

The package installs a helper script at `/data/tailscale/manage.sh`.

| Command              | Description                                                                                                                            |
| -------------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| `status`             | Shows whether `tailscaled` is running and which version is installed, plus any device advisories.                                      |
| `start`              | Starts `tailscaled`.                                                                                                                   |
| `stop`               | Stops `tailscaled`.                                                                                                                    |
| `restart`            | Stops and starts `tailscaled`.                                                                                                         |
| `install [version]`  | Installs Tailscale and applies `tailscale-env`. Exits early if `tailscaled` is already running.                                        |
| `install! [version]` | Same as `install`, but always runs. Use it after editing `tailscale-env`.                                                              |
| `update [version]`   | Installs a newer Tailscale version if one exists. Refuses to run while `tailscaled` is running.                                        |
| `update! [version]`  | Updates Tailscale while it is running and restarts `tailscaled` afterward. If the update fails, Tailscale restarts on the old version. |
| `uninstall`          | Stops and removes Tailscale and its systemd timers.                                                                                    |
| `cert <action>`      | Manages HTTPS certificates. See [Advanced Setup](Advanced-Setup#tls-certificates).                                                     |

### Configuring Tailscale

You can configure Tailscale using the normal `tailscale up` options; it should be on your path after installation.

```sh
tailscale up --advertise-routes=10.0.0.0/24 --advertise-exit-node
```

To change how the `tailscaled` daemon itself runs, see [Configuration](Configuration).

### Restarting Tailscale

Tailscale is managed with `systemd` and the `tailscaled` service (like any other Linux service). You can restart it using the following command.

```sh
systemctl restart tailscaled
```

### Upgrading Tailscale

You can upgrade Tailscale on UniFi OS with `apt` or the `manage.sh` helper script.

#### Using `apt`

```sh
apt update && apt install -y tailscale
```

#### Using `manage.sh`

```sh
/data/tailscale/manage.sh update

# Or, if you are connected over Tailscale and want to run the update anyway
nohup /data/tailscale/manage.sh update!
```

`manage.sh` installs from the channel set by `TAILSCALE_CHANNEL` in `tailscale-env`.

### Automatic updates and firmware upgrades

UniFi OS firmware updates wipe packages installed outside `/data`, including Tailscale. To recover, the package installs a `tailscale-install` systemd timer that runs shortly after boot and then once a day. Each run:

1. Repairs the package's systemd units if needed.
2. Reinstalls Tailscale if it is missing.
3. Updates Tailscale if `TAILSCALE_AUTOUPDATE="true"` and a newer version is available.
4. Starts `tailscaled`.

If a run fails (for example, because the network or disk isn't ready yet during boot), it retries every 5 minutes until it succeeds. Your node identity and settings are kept in `/data/tailscale`, so a reinstalled Tailscale reconnects as the same machine.

To check on it:

```sh
systemctl status tailscale-install.timer
journalctl -u tailscale-install.service
```

### Remove Tailscale

To remove Tailscale, run the following command.

```sh
/data/tailscale/manage.sh uninstall
```

This removes the Tailscale package, its apt source, and the install and certificate renewal timers. It leaves `/data/tailscale` in place, including your `tailscale-env`, Tailscale state, and any certificates, so reinstalling later picks up where you left off. Delete that directory as well for a completely clean removal, and remove the machine from your [Tailscale admin console](https://login.tailscale.com/admin/machines).
