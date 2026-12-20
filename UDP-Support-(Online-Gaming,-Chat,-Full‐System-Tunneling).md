# UDP Support (Online Gaming, Chat, Full-System Tunneling)

## SOCKS5 UDP-CONNECT

By default using the HTTP proxy mode, your Android device will only support TCP connections. This is a super nerdy topic, but to keep things simple, TCP is used for "the normal Internet" and UDP is used for "specific things, like online video games, realtime chat, video calls, and other realtime activity". TCP is well supported in most devices and is by default what a device uses when it refers to "Proxy Connections".

UDP requires a more specific setup as well as some networking knowledge and the drive to debug error messages. It also, importantly, requires the understanding of "when to give up and try something else".

TetherFuseNet has support for SOCKS UDP-CONNECT, meaning that it can connect to a SOCKS5 Server that supports the UDP-CONNECT protocol and communicate through that server. This COULD allow you to do things like play online games, but it requires that you have a SOCKS5 compatible server. There are few in the wild (they may be free or paid) and pyamsoft does NOT specific prescribe any particular one.

On my own personal devices, I use [ProxyBridge](https://github.com/InterceptSuite/ProxyBridge), though again, I do not endorse or recommend any specific tool. Community users may have done more digging and their notes are listed below:

[Use a VPN to tunnel all traffic to the UDP bridge](https://github.com/pyamsoft/tetherfusenet/issues/101#issuecomment-4350331035)


### DNS Resolution

One important note is regarding DNS resolution from a device connected to the TetherFuseNet proxy.
For many devices, the default DNS server assigned by the Wi-Fi Direct hotspot will NOT service DNS.
As such, what I do to get around this is as follows:

In ProxyBridge, I assign my device to use SOCKS connections for the whole system:

<img width="400" height="300" alt="image" src="https://github.com/user-attachments/assets/119d89f1-7932-45d5-8f02-32380c2e52cc" />
<img width="600" height="300" alt="image" src="https://github.com/user-attachments/assets/9c06cd68-d32b-4c42-86ac-15ffea757d12" />

And then I point my DNS by hand to a resolver. In my case, I run a local caching DNS resolver
on `127.0.0.1` but you can use Google DNS or Cloudflare or any preferred service.

The DNS request will be sent over UDP, proxied by TetherFuseNet, resolved on the phone, and then delivered back to the device.

Just remember as with all proxying, this is significantly slower than a direct connection. I recommend a local caching
DNS server so that repeat requests to the same name are faster.