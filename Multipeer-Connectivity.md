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

#### Optional - we should use these!

* `MCBrowserViewControler` - like a normal browser but provides basic UI for browsing nearby device services.
* `MCAdvertiserAssistant` - goes with the above; like a normal advertiser but provides a basic UI for accepting invitations

### Phases

#### Discovery Phase - Get the devices to connect

* **Browse**: one app uses a browser object to browse for nearby peers that want to join a session.
* **Advertise**: another app uses an advertiser to tell nearby peers that it's available to be invited to a session (of a specific type (NB I think the advertiser is the one looking to _join_ a service, which is bad naming really)
* **Invite**: After the user chooses which peers to add, the browser **invites** those peers to join the session, and they can accept or reject.
* **Connect**: If they accept, the browser establishes a connection with the advertiser, and hooks up the advertiser's peer to a session.
  * The browser's session object knows who the browser wants to connect to, by making a record of their peer ID.

#### Session Phase

* App can directly communicate with one or more peers within the session.
* The framework notifies the app when peers join/leave via **delegate** callbacks.
* If the app moves into the background, open sessions will be disconnected!


## Messages

* Three ways to send messages:
  * Block of bytes (a data object) - the simplest.
  * A file
  * Open a stream to another device (could be worth looking into for card locations)
* Can send messages in two different modes:
  * Reliable: slower but guarantees will get there and in right order. Use for app-critical data.
  * Unreliable: faster, but cant guarantee will arrive in right order or at all. Use if speed is more important than that. **Worth considering if reliable proves too slow**.

### Send Data

* Call MCSession.send with arguments:
  * data: the info you want to send, formatted as an NSData object (somehow)
  * toPeers: array of MCPeerIDs to send it to.
  * with: mode of sending - reliable or unreliable
  * error: error parameter. Framework will set this for you in case something goes wrong.

### Receiving Data

* When the message comes in, the receiver will be notified via a session **delegate** method (i.e. a method that is defined in whatever we have set the session's delegate as, e.g. the viewcontroller), with parameters that we can play with inside that method's body:
  * session: the current session
  * didReceiveData: NSData object, the same as that specified by the sender
  * fromPeer: who sent it

## Disconnecting

* To disconnect self from a session, need only call session.disconnect - others will be notified by the didChangeState callback
* 


Further reading:



https://www.appcoda.com/chat-app-swift-tutorial/ (great explanation of different roles at the beginning - could do worse than starting here)
https://www.youtube.com/watch?v=eNWOkm3e8qo (official apple explanation of it - actually helps a lot. Another good place to start.)
https://www.youtube.com/watch?v=H5c4vo6p5Fg&feature=youtu.be (nice short video with a simple implementation)
https://www.toptal.com/ios/collusion-ios-multipeerconnectivity (clearly written, but does some unnecessary things)
https://developer.apple.com/documentation/multipeerconnectivity (official docs - bit hard to follow)
