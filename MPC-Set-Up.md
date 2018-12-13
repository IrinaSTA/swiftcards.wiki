Basic components of code you will need:

1. `import MultipeerConnectivity' 
2. define peer ID, session and advertiser assistant
3. add encryption
4. tell iOS that your ViewController conforms to the MCSessionDelegate and MCBrowserViewControllerDelegate
5. Conforming ViewController to those delegates, requires these functions: session didReceive, didStartReceivingResourcesWithName, didFinishReceivingResourceWithName, and browserViewControllerDidFinish and browserViewControllerWasCancelled
6. Function for what to do when session is connected, connecting or is not connected
7. Function for sending data
8. Function for receiving data
9. Function for hosting a session
10. Function for joining a session

In addition, in one article these have been identified as important for stress-free implementation:
- devices are identified by MCPeerID objects, which are wrapped strings. However, as they are objects, if you create two MCPeerIDs with identical strings, they will not be the same, as they will be two different objects. 
Therefore MCPeerIDs must be passed around, not copied. The author suggests storing them using NSArchiver (not sure what that is or why this is good)
- MCSession can be used to communicate between more than two devices in theory, but there is a lack of documentation on this. The author suggests creating one session per host/client pair.
- MPS will not work while your app is in the background (what does this mean?). The author suggests disconnecting and tearing down all of app's MCSessions when app is in the background.

Implementation for the above can vary. 
Here is a singleton pattern: https://www.toptal.com/ios/collusion-ios-multipeerconnectivity
Not a singleton pattern: https://www.ralfebert.de/ios/tutorials/multipeer-connectivity/
A simpler example: https://www.hackingwithswift.com/example-code/system/how-to-create-a-peer-to-peer-network-using-the-multipeer-connectivity-framework

The singleton pattern has this implementation:

- 