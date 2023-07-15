Always try using your device's web browser (which always honors Android proxy settings) to see if you are still able to access things.



Specific apps that are known to have issues are as follows:

## Anything using UDP  
Stuff like games and some streaming services will use UDP and thus not work.

## Anything using Websockets (wss)  
These are usually things like realtime chat apps and other things that require a realtime connection.


### Facebook Messenger  
Weirdly enough, you can SEND messages, you just can't RECEIVE any (it is a little slow, I'll work to speed up the performance)

What does seem to work though is using Messenger on a proxy through a mobile web browser (which always honors the Android Proxy settings), and using the Desktop version of the mobile website. Weird - but for now it seems to at least be one way to use Messenger on a phone via a proxy connection. Please note that the websocket doesn't seem to open correctly, so you may not see messages in real time - but refreshing the page (lame) will deliver the new messages.

For now, unless I can figure something out, you'll have to

Use mobile web browser in desktop mode
Sending works fine, but is kinda slow
Refresh the page manually to see new messages

Lame, I know, sorry. But for now this is the best I can do seeing that Facebook actively does not want you on a proxy (probably so they can track the device and whatnot, as Facebook does).


### Android Auto (Carplay)

Carplay uses Wi-Fi direct, we use Wi-Fi Direct, and there can be only one. It seems like if you try to use TetherFi while using Carplay, it doesn't work because of this clash of ownership over the Wi-Fi direct group.