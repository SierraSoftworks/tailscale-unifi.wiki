## Troubleshooting

> [!NOTE]
> The notices printed by the installer and `manage.sh status` link to the matching sections of the [README](https://github.com/SierraSoftworks/tailscale-unifi#troubleshooting). This page mirrors that content; the section names and anchors are kept the same.

The installer and `manage.sh status` print a `NOTICE:` for hardware with known device-specific issues, linking to the relevant entry below. Notices are informational only and never change your configuration. To silence them, set `TAILSCALE_ADVISORIES="false"` in `/data/tailscale/tailscale-env`.

### Slow TCP throughput on Cloud Gateway devices

**Affects:** UniFi Cloud Gateway Max (reported in [#205](https://github.com/SierraSoftworks/tailscale-unifi/issues/205)); other Cloud Gateway models may be affected.

**Symptoms:** With Tailscale running in TUN mode as a subnet router, TCP connections from tailnet peers to LAN hosts behind the gateway are unusably slow (hundreds of kbps, heavy retransmits) while `ping` works and userspace networking mode runs at full speed.

**Cause:** Tailscale coalesces decrypted TCP segments into large GSO super-packets before handing them to the kernel. The Cloud Gateway's LAN port TSO engine mishandles these forwarded packets, so only small retransmitted segments get through. This is an upstream issue between Tailscale and UniFi OS; the settings below work around it.

**Confirm the cause:** Before changing Tailscale's configuration, prove that TSO on the LAN bridge is responsible. Disable it at runtime and re-run your throughput test (`iperf3` from a tailnet peer to a LAN host, or a large file transfer):

```sh
# Substitute the bridge for the affected network; br0 is the default LAN
ethtool -K br0 tso off
```

If throughput recovers, this entry applies to you. Re-enable TSO afterward with `ethtool -K br0 tso on`, since this setting affects all routed traffic on the bridge, is lost on reboot, and can be silently reverted when UniFi reconfigures the bridge. If throughput does not recover, the cause is elsewhere; see [Reporting device-specific issues](#reporting-device-specific-issues).

**Fix:** Tell Tailscale not to build the super-packets in the first place, so the LAN port never receives them.

```sh
# 1. Add the setting to your tailscale-env file
echo 'TS_TUN_DISABLE_TCP_GRO=1' >> /data/tailscale/tailscale-env

# 2. Apply the configuration and restart tailscaled
#    (install! is required while tailscaled is running)
/data/tailscale/manage.sh install!
```

This persists across reboots and package upgrades and only affects Tailscale traffic. Once set, the notice for this issue no longer appears.

> [!NOTE]
> `TS_TUN_DISABLE_TCP_GRO=1` trades a hardware offload for correctness. On a device that is not affected by this issue, Tailscale has to hand every decrypted segment to the kernel individually rather than in batches, which raises CPU usage per packet and can lower peak TCP throughput over the tunnel. Set it only after the confirmation step above shows it is needed.

### Userspace networking on NVR and NAS devices

**Affects:** UniFi Next-Gen NVR and Next-Gen Storage families (UNVR, UNVR Pro, UNAS Pro, and similar).

**Symptoms:** No `tailscale0` interface. Machines on the local network cannot reach tailnet addresses or subnets advertised by other nodes, and connections arriving from the tailnet appear to LAN hosts to originate from the device itself.

**Cause:** These kernels do not ship the TUN module, so the installer configures `--tun userspace-networking` automatically. In this mode, Tailscale terminates tailnet connections in its own network stack and re-originates them from the device, effectively NAT-ing all traffic. Using the device as an exit node or subnet router for inbound access to the local network still works. Still, local machines see the device's address rather than the tailnet peer's, and traffic from the local network cannot be routed into the tailnet, so site-to-site routing isn't possible.

**Fix:** None available on this hardware. If you need site-to-site routing or want local machines to reach the tailnet, run that subnet router on a Cloud Gateway or another device with TUN support.

### No tailscale0 interface on a gateway

Legacy versions of the tailscale-unifi script configured Tailscale to run in userspace networking mode instead of as a TUN interface so that you wouldn't see it in the `ip addr` list. Re-running the installer keeps that setting. If your device supports TUN (it is not an NVR or NAS), follow [Switching to TUN mode](Advanced-Setup#switching-to-tun-mode).

### Configuration changes have no effect

`manage.sh install` exits early when `tailscaled` is already running. After editing `/data/tailscale/tailscale-env`, run `/data/tailscale/manage.sh install!` instead. See [Configuration](Configuration).

### Tailscale is missing after a firmware update

Firmware updates remove Tailscale, and the `tailscale-install` timer reinstalls it about two minutes after boot, retrying every 5 minutes until it succeeds. If it does not come back, check the timer and its logs:

```sh
systemctl status tailscale-install.timer
journalctl -u tailscale-install.service
```

You can also reinstall straight away with `/data/tailscale/manage.sh install`. See [Management](Management#automatic-updates-and-firmware-upgrades).

### Reporting device-specific issues

When [opening an issue](https://github.com/SierraSoftworks/tailscale-unifi/issues), include the output of the following commands so the problem can be tied to a specific model, firmware, and kernel:

```sh
ubnt-device-info model
ubnt-device-info firmware_detail
uname -r
tailscale version
cat /data/tailscale/tailscale-env
```
