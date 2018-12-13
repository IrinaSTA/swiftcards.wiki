# Multipeer (peer-to-peer) Connectivity

## What is it

### Peer to Peer

* Connection between multiple devices, called 'peers'
* A device can act as a server, a client, or both at the same time. The server serves a **service**. Say that three times fast.

### The Multipeer Connectivity Framework

* Apple's iOS Multipeer Connectivity framework is a way of achieving peer-to-peer communications. 
* It's a wrapper on top of something called 'Bonjour', Apple's implementation of zero-configuration networking.
* It uses Wi-Fi (both normal 'infrastructure' Wi-Fi and special bluetooth-y peer-to-peer Wi-Fi) to discover other devices. It used to use bluetooth but this has been superseded by the peer-to-peer Wi-Fi since iOS 11+. It might also use ethernet but really who cares?
* Here's a diagram of the stages required in multipeer connectivity:

![multipeer connectivity diagram](https://uploads.toptal.io/blog/image/127382/toptal-blog-image-1539719627966-dfbe01b70af30d55bcfbccae89a1dfa2.png)

A. MCNearbyServiceAdvertiser.startAdvertisingForPeers()

B. MCNearbyServiceBrowser.startBrowsingForPeers()

C. MCNearbyServiceBrowserDelegate.browser(:foundPeer:withDiscoveryInfo:)

D. MCNearbyServiceBrowser.invitePeer(...)

E. MCNearbyServiceAdvertiserDelegate.didReceiveInvitationFromPeer(...)

F. Call the invitationHandler in didReceiveInvitation

G. Create the MCSession

H. MCSession.send(...)

I. MCSessionDelegate.session(_:didReceive:data:peerID)

J. MCSession.disconnect()

### Key classes

* `MCSession` - manages communications between peers. Can send messages, files etc. via a session. The session's _delegate_ will be notified when a peer receives the message.
  * These CAN be used for more than two devices, but some people recommend that it's stabler to create one for each peer.

* `MCPeerID` - unique string identifier for individual peer devices. NB: two PeerIDs with the same string are NOT identical: you need to pass the object reference around.
  * Can be useful to cache this in someway, e.g. using `NSKeyedArchiver` to store it in user defaults.

* `MCNearbyServiceAdvertiser` - allows you to broadcast your service name to nearby devices, so they can connect to you.

* `MCNearbyServiceBrowser` - lets you search for other devices that are advertising.
  * The advertiser and browser will need a string to identify your app (a 'service type'), e.g. "SwiftCards"

* `MCBrowserViewControler` - provides basic UI for browsing nearby device services, but this is optional.

### Phases

#### Discovery Phase

* App uses an MCNearbyServiceBrowser object to browse for nearby peers.
* App also uses an MCNearbyServiceAdvertiser to tell nearby peers that it's available to be invited to a session.
* After the user chooses which peers to add, the app invites those peers to join the session, and they can accept or reject.
* If they accept, the browser establishes a connection with advertiser.

#### Session Phase

* App can directly communicate with one or more peers within the session.
* The framework notifies the app when peers join/leave via **delegate** callbacks.
* If the app moves into the background, open sessions will be disconnected!


## Sending Messages

* Three ways to send messages:
  * Block of bytes (a data object) - the simplest.
  * A file
  * Open a stream to another device




Further reading:

https://developer.apple.com/documentation/multipeerconnectivity
https://www.toptal.com/ios/collusion-ios-multipeerconnectivity
https://www.ralfebert.de/ios/tutorials/multipeer-connectivity/
https://www.raywenderlich.com/2900-how-to-make-a-simple-playing-card-game-with-multiplayer-and-bluetooth-part-1
https://www.youtube.com/watch?v=JwqsbsyN3LA