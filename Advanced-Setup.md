## Tailscale SSH

Make sure you're running the latest version of Tailscale, then run `tailscale up --ssh` to enable it. You'll need to set up SSH ACLs in your account by following [this guide](https://tailscale.com/kb/1193/tailscale-ssh/).

```sh
# Update Tailscale to its latest version
/data/tailscale/manage.sh update!

# Enable SSH advertisement through Tailscale
tailscale up --ssh
```

## TLS Certificates

Tailscale can generate valid HTTPS certificates for your device using Let's Encrypt. This requires MagicDNS and HTTPS to be enabled in your Tailscale admin console.

```sh
# Generate a certificate
/data/tailscale/manage.sh cert generate

# Show the stored certificate's paths and expiry date
/data/tailscale/manage.sh cert info

# Renew an existing certificate before it expires. If it is the active UniFi
# certificate, the same UniFi certificate record is updated automatically.
/data/tailscale/manage.sh cert renew

# Install certificate into UniFi OS
/data/tailscale/manage.sh cert install-unifi

# Restart UniFi Core after the initial installation
systemctl restart unifi-core
```

Certificates are stored in `/data/tailscale/certs/` and expire after 90 days. Tailscale automatically determines the hostname from your configuration.

You only need to restart UniFi Core after the first `cert install-unifi manually`. Later renewals restart it for you when the UniFi certificate changes.

### Automatic renewal

On UniFi OS, a systemd timer is automatically installed when you generate your first certificate. This timer runs weekly to check and renew certificates before they expire.

If the active UniFi certificate was installed from Tailscale (it matches the Tailscale certificate, or was issued for this device's Tailscale hostname) and differs from the current Tailscale certificate, renewal updates its files and database record and restarts UniFi Core. This also catches up after Tailscale renews the certificate in the background, which it does once the certificate is inside its renewal window. It leaves certificates for other hostnames untouched.

If updating the UniFi certificate fails, it restores the previous certificate.

## Subnet Router

Configure Tailscale as you would on any other machine.

```sh
# Specify the routes you'd like to advertise using their CIDR notation
tailscale up --advertise-routes="10.0.0.0/24,192.168.0.0/24"
```

This lets devices on your tailnet reach your local network. To also let machines on your local network reach the tailnet, see the next section.

## Routing local network traffic to Tailscale endpoints

As of January 30, 2025, [two][tailscale-pr10828] [changes][tailscale-pr14452] to Tailscale now automatically route traffic from machines on your local network to Tailscale endpoints. Much credit goes to @tomvoss and @jasonwbarnett, who contributed significant effort to the initial implementation, detailed in [this GitHub discussion][tailnet-routing-discussion]. Before continuing, review Tailscale's [subnet router documentation][tailscale-subnet-router-docs] and make sure you understand subnet routers independently of UniFi OS.

> [!IMPORTANT]
> This requires TUN mode. It is not possible on devices that only support userspace networking (the NVR and NAS families). See [Troubleshooting](Troubleshooting#userspace-networking-on-nvr-and-nas-devices).

### Prerequisites

> [!NOTE]
> You do not need to manually enable `net.ipv4.ip_forward` on your UniFi OS device, as it is enabled by default. If you want to confirm its status, run:

```sh
sysctl net.ipv4.ip_forward
```

> [!WARNING]
> Make these changes over a direct network connection to your UniFi OS device, as you may lose access if you misconfigure Tailscale or other network settings.

### Switching to TUN mode

New installs of tailscale-unifi use TUN mode automatically on compatible devices.

Re-running `install.sh` on a device that already has tailscale-unifi keeps your existing `/data/tailscale/tailscale-env`, including any `--tun userspace-networking` flag. So you'll need to switch an existing install manually.

If you have been running Tailscale on your UniFi device for a while, you may be using "userspace" networking mode. Edit your `/data/tailscale/tailscale-env` file and ensure that the `TAILSCALED_FLAGS` variable does **NOT** include the `--tun userspace-networking` flag. Unless you have manually configured any other options, it should look like this:

```sh
PORT="41641"
TAILSCALED_FLAGS=""
TAILSCALE_FLAGS=""
TAILSCALE_AUTOUPDATE="true"
TAILSCALE_CHANNEL="stable"
TAILSCALE_ADVISORIES="true"
```

Then reconfigure Tailscale by running `/data/tailscale/manage.sh install!`, which updates your `/etc/default/tailscaled` file to use the new configuration and restarts the `tailscaled` service.

### Verifying your setup

To ensure that Tailscale is running correctly, check for the existence of the `tailscale0` network interface:

```sh
ip link show tailscale0
```

A successful setup should return output similar to:

```text
129: tailscale0: <POINTOPOINT,MULTICAST,NOARP,UP,LOWER_UP> mtu 1280 qdisc pfifo_fast state UNKNOWN mode DEFAULT group default qlen 500
    link/none
```

If you see `Device "tailscale0" does not exist`, you are still running in [userspace networking mode][tailscale-userspace-networking-docs], which will not work. Follow the steps above to switch to TUN mode and try again.

### Final configuration

Once you have verified that you are not running in userspace networking mode, proceed with configuring Tailscale:

```sh
tailscale up --advertise-exit-node --advertise-routes="<one-or-more-local-subnets>" --snat-subnet-routes=false --accept-routes --reset
```

Example:

```sh
tailscale up --advertise-exit-node --advertise-routes="10.0.0.0/24" --snat-subnet-routes=false --accept-routes --reset
```

For more details on available options, see the official [tailscale up command documentation][tailscale-up-docs].

> [!TIP]
> If TCP connections through the gateway are very slow once this is set up but `ping` works, see [Slow TCP throughput on Cloud Gateway devices](Troubleshooting#slow-tcp-throughput-on-cloud-gateway-devices).

[tailscale-pr10828]: https://github.com/tailscale/tailscale/pull/10828
[tailscale-pr14452]: https://github.com/tailscale/tailscale/pull/14452
[tailnet-routing-discussion]: https://github.com/SierraSoftworks/tailscale-unifi/discussions/51
[tailscale-subnet-router-docs]: https://tailscale.com/kb/1019/subnets
[tailscale-up-docs]: https://tailscale.com/kb/1241/tailscale-up
[tailscale-userspace-networking-docs]: https://tailscale.com/kb/1112/userspace-networking
