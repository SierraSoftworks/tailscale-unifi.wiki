This repo provides the scripts needed to install and run [Tailscale](https://tailscale.com) on your [UniFi Cloud Gateways](https://ui.com/cloud-gateways). It provides a persistent service, automatic updates, and a default configuration that works out of the box on most [UniFi Cloud Gateways](https://ui.com/cloud-gateways).

## Installation

1. Run the `install.sh` script to install the latest version of the Tailscale UniFi package on your device.

   ```sh
   # Install the latest version of Tailscale UniFi
   curl -sSLq https://raw.githubusercontent.com/SierraSoftworks/tailscale-unifi/main/install.sh | sh
   ```

2. Run `tailscale up` to start Tailscale.
3. Follow the on-screen steps to configure Tailscale and connect it to your network.
4. Confirm that Tailscale is working by running `tailscale status`

> [!TIP]
> Check [Compatibility](Compatibility) before installing. On devices without TUN support (NVR and NAS families), the installer automatically switches to userspace networking, which limits what Tailscale can do. See [Troubleshooting](Troubleshooting#userspace-networking-on-nvr-and-nas-devices).

### Installing a specific version

`install.sh` accepts a tailscale-unifi release tag as its first argument, and the Tailscale version to install through the `TAILSCALE_VERSION` environment variable. Both default to the latest release.

```sh
# Install a specific tailscale-unifi release
curl -sSLq https://raw.githubusercontent.com/SierraSoftworks/tailscale-unifi/main/install.sh | sh -s -- <release-tag>

# Install a specific Tailscale version
curl -sSLq https://raw.githubusercontent.com/SierraSoftworks/tailscale-unifi/main/install.sh | TAILSCALE_VERSION="<tailscale-version>" sh
```

> [!NOTE]
> A pinned Tailscale version is replaced by the latest one at the next daily update check unless you set `TAILSCALE_AUTOUPDATE="false"`. See [Configuration](Configuration).

## Updates

### Tailscale

While `TAILSCALE_AUTOUPDATE="true"` (the default), Tailscale is updated automatically shortly after boot and then once a day from the channel set by `TAILSCALE_CHANNEL`. The same check reinstalls Tailscale if a UniFi OS firmware update has wiped it. See [Management](Management#automatic-updates-and-firmware-upgrades) for details and for manual updates.

### The tailscale-unifi package

To update the tailscale-unifi scripts themselves, re-run the installer and then apply the configuration:

```sh
# Install the latest version of Tailscale UniFi
curl -sSLq https://raw.githubusercontent.com/SierraSoftworks/tailscale-unifi/main/install.sh | sh

# Then run the following to complete the update
/data/tailscale/manage.sh install!
```

Re-running the installer keeps your existing `/data/tailscale/tailscale-env`. The new release appends settings with default values, and it doesn't overwrite anything you've set. This includes the `--tun userspace-networking` flag, so an older install isn't automatically switched to TUN mode. See [Advanced Setup](Advanced-Setup#switching-to-tun-mode).

The second step is needed because the installer runs `manage.sh install`, which exits early when `tailscaled` is already running. `install!` always applies the configuration and restarts `tailscaled`.

## Wiki pages

- [Compatibility](Compatibility): which UniFi devices and UniFi OS versions are supported
- [Configuration](Configuration): every setting in `tailscale-env`, and passing `TS_*` environment variables to `tailscaled`
- [Management](Management): `manage.sh` commands, restarting, upgrading, and removing Tailscale
- [Advanced Setup](Advanced-Setup): Tailscale SSH, HTTPS certificates, subnet routing and routing your LAN into the tailnet
- [Troubleshooting](Troubleshooting): known device-specific issues and what to include when reporting a problem
