# VPN

## Not Officially Supported: Best-Effort Only

VPN's are not "officially" supported with TetherFuseNet only because there are so
many VPN applications with so many different ways to connect.

VPNs are supported via a "best-effort" basis, feel free to make new issues
to get help regarding attempting connections.

Essentially all VPN connections boil down to the following:

## VPN Caveats

```
tl;dr: Connect your TetherFuseNet device to the VPN directly. Connect your OTHER device
       to TetherFuseNet, but DO NOT connect the OTHER device to the VPN.
```

Let's assume you want to connect your laptop to a VPN using TetherFuseNet.

Please read [this page](https://github.com/pyamsoft/tetherfusenet/wiki/How-TetherFuseNet-Works) first.  
Once you understand generally how TetherFuseNet works, you will understand this next statement:

In order for your laptop to be on a VPN, your TetherFuseNet device must be on a VPN.  
You should never directly connect your laptop to a VPN when using TetherFuseNet.

You should enable the "VPN" tweak in TetherFuseNet, and YOU MUST go into your VPN app and
enable a setting (if available) that looks something like "local network" or "network sharing"
This is a feature that will allow the VPN to "let in" local connections, specifically the
special IP address that TetherFuseNet is set up on (which is usually 192.168.49.1). Without this
tweak in the VPN app itself, this WILL NOT WORK.

## VPN Notes

### Mullvad

You should enable the `Local network sharing` option in the `VPN settings` page.

### Tailscale

You need to connect to Tailscale on your TetherFuseNet device, AND configure the `tailscaled` daemon
on your laptop/desktop machine. The `tailscaled` daemon must be connected to the VPN. You can do
this via the CLI by exporting the `HTTP_PROXY` and `HTTPS_PROXY` variables into the environment
before running the daemon, AFTER connecting to the TetherFuseNet proxy.

On Linux, this means you would have to use `systemctl set-environment` to export the variables,
and then restart `tailscale.service`