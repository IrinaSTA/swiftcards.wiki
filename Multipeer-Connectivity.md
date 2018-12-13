# Multipeer (peer-to-peer) Connectivity

## What is it

### Peer to Peer

* Connection between multiple devices, called 'peers'
* One device acts as a server, others are clients that connect to it.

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

### Objects

* 






Further reading:

https://developer.apple.com/documentation/multipeerconnectivity
https://www.toptal.com/ios/collusion-ios-multipeerconnectivity
https://www.ralfebert.de/ios/tutorials/multipeer-connectivity/
https://www.raywenderlich.com/2900-how-to-make-a-simple-playing-card-game-with-multiplayer-and-bluetooth-part-1
https://www.youtube.com/watch?v=JwqsbsyN3LA