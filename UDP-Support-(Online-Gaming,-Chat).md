# UDP Support

By default using the HTTP proxy mode, your Android device will only support TCP connections. This is a super nerdy topic, but to keep things simple, TCP is used for "the normal Internet" and UDP is used for "specific things, like online video games, realtime chat, video calls, and other realtime activity". TCP is well supported in most devices and is by default what a device uses when it refers to "Proxy Connections".

UDP requires a more specific setup as well as some networking knowledge and the drive to debug error messages. It also, importantly, requires the understanding of "when to give up and try something else".

TetherFuseNet has support for SOCKS UDP-CONNECT, meaning that it can connect to a SOCKS5 Server that supports the UDP-CONNECT protocol and communicate through that server. This COULD allow you to do things like play online games, but it requires that you have a SOCKS5 compatible server. There are few in the wild (they may be free or paid) and pyamsoft does NOT specific prescribe any particular one.

On my own personal devices, I use [ProxyBridge](https://github.com/InterceptSuite/ProxyBridge), though again, I do not endorse or recommend any specific tool. Community users may have done more digging and their notes are listed below

[Use a VPN to tunnel all traffic to the UDP bridge](https://github.com/pyamsoft/tetherfusenet/issues/101#issuecomment-4350331035)