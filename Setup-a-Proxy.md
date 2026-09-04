# Setup a Proxy

These instructions apply to all hotspot types. For setting up a specific hotspot type, see the section below.

## Hotspot Type

For Wi-Fi Direct (default) see [here](https://github.com/pyamsoft/tetherfusenet/wiki/Preparing-a-Wi%E2%80%90Fi-Direct-Hotspot)  
For USB Tethering (RNDIS) see [here](https://github.com/pyamsoft/tetherfusenet/wiki/Preparing-an-RNDIS-Direct-Hotspot)

## Proxy Setup Instructions

### Testing a Connection

Once you've setup your proxy with MANUAL settings, you may wish to test the validity of your connection.
Please **do not use ping** to test. **ping** is a tool which speaks ICMP, but TetherFuseNet as a proxy only speaks HTTP.
To keep a complex topic simple, these are two different "network languages" and they are not compatible with each other.
*ping* will NEVER work even over a valid TetherFuseNet proxy connection. You should instead attempt to navigate to a website, like
[example.com](https://example.com) in your web browser. Please note that modern browsers may also use a technology called
*DNS over HTTPS*, which must be set to **off** to browse properly with TetherFuseNet

### HTTP / HTTPS

You want to set up a MANUAL proxy for both HTTP and HTTPS. Your `URL` and `Port` should be
provided by the TetherFuseNet app on the Hotspot status screen when it is running.

#### Web Browsers
All Web Browsers have their *OWN* proxy settings pages, usually named "Network Settings" or "Proxy Settings" within the
application itself. They MUST be configured individually as they DO NOT respect the system proxy settings at all by default.

#### Windows
![Proxy Manual Configuration](https://github.com/pyamsoft/tetherfusenet/assets/7267458/0d0bf0f6-64af-4593-b497-43ffbd3be98b)


#### MacOS

##### GUI

You should set the Proxy settings in the Network -> Details panel.

![Proxy Manual Configuration](https://github.com/pyamsoft/tetherfusenet/assets/7267458/bdf2cb5d-5dbb-4a49-a9e5-0cf274aca233)


##### CLI
On the command line, some programs will respect the environment option `http_proxy` and `https_proxy`.
You must configure your shell as follows.
```bash
$ export http_proxy="http://${TETHERFUSENET_HOST}:${TETHERFUSENET_PORT}"
$ export https_proxy="https://${TETHERFUSENET_HOST}:${TETHERFUSENET_PORT}"
$ export HTTP_PROXY="http://${TETHERFUSENET_HOST}:${TETHERFUSENET_PORT}"
$ export HTTPS_PROXY="https://${TETHERFUSENET_HOST}:${TETHERFUSENET_PORT}"  
```

So for a setup with a proxy URL of `192.168.49.1` and a port of `8228` your exact command is
```bash
$ export http_proxy="http://192.168.49.1:8228"
$ export https_proxy="https://192.168.49.1:8228"
$ export HTTP_PROXY="http://192.168.49.1:8228"
$ export HTTPS_PROXY="https://192.168.49.1:8228"
```

A CLI program may not respect these global options though and may provide its own method for
configuring proxy connections.


#### Linux

##### GUI

Depending on your desktop environment, your options may visually appear different.
Configuration though is the same.

![Proxy Manual Configuration](https://github.com/pyamsoft/tetherfusenet/assets/7267458/bb15da31-db98-45f3-8f2d-6a0db01ce352)


##### CLI
On the command line, some programs will respect the environment option `http_proxy` and `https_proxy`.
You must configure your shell as follows.
```bash
$ export http_proxy="http://${TETHERFUSENET_HOST}:${TETHERFUSENET_PORT}"
$ export https_proxy="https://${TETHERFUSENET_HOST}:${TETHERFUSENET_PORT}"
$ export HTTP_PROXY="http://${TETHERFUSENET_HOST}:${TETHERFUSENET_PORT}"
$ export HTTPS_PROXY="https://${TETHERFUSENET_HOST}:${TETHERFUSENET_PORT}"  
```

So for a setup with a proxy URL of `192.168.49.1` and a port of `8228` your exact command is
```bash
$ export http_proxy="http://192.168.49.1:8228"
$ export https_proxy="https://192.168.49.1:8228"
$ export HTTP_PROXY="http://192.168.49.1:8228"
$ export HTTPS_PROXY="https://192.168.49.1:8228"
```

A CLI program may not respect these global options though and may provide its own method for
configuring proxy connections.

#### Android

You first need to connect to the Wi-Fi network, and then in to Manage
Network and edit the Proxy Settings to Manual.

<img src="https://github.com/pyamsoft/tetherfusenet/assets/7267458/106ec6df-399a-4e5b-9bba-3f255bf6353c" width="400" alt="Android Proxy Settings" />

### SOCKS / SOCKS4 / SOCKS5 / SOCKS4A / SOCKS5H

Newer versions of TetherFuseNet have support for running a SOCKS proxy along side an HTTP proxy.

SOCKS is a more technically inclined solution than a simple HTTP proxy is - and not every device supports SOCKS.  
If you are investigating if your device supports SOCKS, specifically TetherFuseNet requires a device that supports either SOCKS4a, or SOCKS5h.
These specific SOCKS versions are needed because both 4a and 5h mean that DNS is resolved on the device running the SOCKS server.
In many cases while you are using TetherFuseNet, your client device will not have access to a regular DNS server, so only these specific SOCKS protocols will work.

#### Windows, macOS, and Linux

Active discussion around SOCKS proxy configuration is ongoing in [this issue](https://github.com/pyamsoft/tetherfusenet/issues/101). pyamsoft apps does not make any single recommendation for a cross-platform supported SOCKS proxy client, but pyamsoft personally uses [ProxyBridge](https://github.com/InterceptSuite/ProxyBridge) for personal machines, and is infact the maintainer of the [proxybridge-git](https://aur.archlinux.org/packages/proxybridge-git) PKGBUILD on the ArchLinux AUR.

#### Android
Sadly, SOCKS is not supported by the Android OS at the system level. Individual apps may have support for SOCKS however, and these will be configured on an app-by-app basis.


## Fun with TetherFuseNet
See some fun nerdy things you can do with TetherFuseNet [here](https://github.com/pyamsoft/tetherfusenet/wiki/Fun-With-TetherFuseNet)
