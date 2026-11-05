## Compatibility

> [!TIP]
> You can confirm your UniFi OS (UOS) version by running `/usr/bin/ubnt-device-info firmware_detail`

This package is compatible with UniFi OS 2.x or later and works on the following UniFi families:

- Any variant of the UniFi Cloud Gateway family
- Any variant of the UniFi Control Plane family
- Any variant of the UniFi Independent Gateway family
- Any UniFi device running UniFi OS 2.x or later and not listed above or below

> [!NOTE]
> Some Cloud Gateway models have a known issue with slow TCP throughput when used as a subnet router in TUN mode. The installer and `manage.sh status` print a notice on these devices. See [Slow TCP throughput on Cloud Gateway devices](Troubleshooting#slow-tcp-throughput-on-cloud-gateway-devices).

> [!NOTE]
> These devices are supported only in userspace networking mode, because their kernel does not support the required modules. The installer configures this automatically. Exit node use and inbound subnet routing still work, but traffic is NAT-ed through the device and local machines cannot reach the tailnet, so site-to-site routing is not possible. See [Userspace networking on NVR and NAS devices](Troubleshooting#userspace-networking-on-nvr-and-nas-devices).

- Any variant of the UniFi Next-Gen NVR family
- Any variant of the UniFi Next-Gen Storage family

> [!IMPORTANT]
> This package is **NOT** compatible with these UniFi device variants:

- Any variant of the UniFi Cloud Key Gen 1 (UCK-G1)
- Any variant of the UniFi Security Gateway (USG)
- Any variant of the UniFi Travel Router (UTR)
- Any variant of a UniFi device running BusyBox
- Any variant of a UniFi device running UniFi OS 1.x (Legacy OS w/ Podman)
- Any variant of a UniFi device that has reached end-of-life (EoL) and is not listed above

We expect this to work on most UniFi devices, but if you run into any problems, please [open an issue](https://github.com/SierraSoftworks/tailscale-unifi/issues) and include the details listed in [Reporting device-specific issues](Troubleshooting#reporting-device-specific-issues), along with the steps you took to install Tailscale and any errors you encountered.

> [!WARNING]
> This package is no longer compatible with UniFi OS 1.x (Legacy OS w/ Podman). If you cannot upgrade to the latest stable UniFi OS version, use the [latest v2.x release](https://github.com/SierraSoftworks/tailscale-unifi/releases/tag/v2.8.0) from the `legacy` branch of this repository. We no longer maintain support for UniFi OS 1.x.
