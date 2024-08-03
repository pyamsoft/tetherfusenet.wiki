# VPN

## Not Officially Supported: Best-Effort Only

VPN's are not "officially" supported with TetherFi only because there are so
many VPN applications with so many different ways to connect.

VPNs are supported via a "best-effort" basis, feel free to make new issues
to get help regarding attempting connections.

Essentially all VPN connections boil down to the following:

## VPN Caveats

```
tl;dr: Connect your TetherFi device to the VPN directly. Connect your OTHER device
       to TetherFi, but DO NOT connect the OTHER device to the VPN.
```

TetherFi work by creating something called a "proxy". Let's take a small example,
you are trying to connect a laptop to a work VPN via TetherFi. When you connect
your laptop, TetherFi talks to the Internet "for your laptop", so all Internet traffic
looks a little something like this:

```
laptop: I want to view google.com -> (sent to TetherFi)
TetherFi: Ok, I am a phone. I will ask the Internet for "google.com" -> (sent to Internet)
Internet: I am seeing a request from a phone for "google.com", here is that website, phone -> (sent to TetherFi)
TetherFi: I saw a response to "google.com", here you go laptop -> (sent to laptop)
laptop: I see "google.com"
```

All connections essentially look like this. Thus, in order for your laptop to be on a VPN,
actually your TetherFi device must be on a VPN so that requests are actually sent
over it.

You should enable the "VPN" tweak in TetherFi, and YOU MUST go into your VPN app and
enable a setting (if available) that looks something like "local network" or "network sharing"
This is a feature that will allow the VPN to "let in" local connections, specifically the
special IP address that TetherFi is set up on (which is usually 192.168.49.1). Without this
tweak in the VPN app itself, this WILL NOT WORK. 