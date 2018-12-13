### Basic components of code you will need:

1. import MultipeerConnectivity into whatever file you are creating - this gives access to the MP framework built in classes of MCSession, MCNearbyServiceAdvertiser, MCAdvertiserAssistant, MCNearbyServiceBrowser, MCBrowserViewController and MCPeerID - see [MP Framework](https://github.com/IrinaSTA/swiftcards/wiki/Multipeer-Connectivity) for what these do 
2. define peer ID, session and advertiser assistant
3. add encryption (?)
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

### Various implementation examples for the above:. 
- A singleton pattern: https://www.toptal.com/ios/collusion-ios-multipeerconnectivity
- Not a singleton pattern: https://www.ralfebert.de/ios/tutorials/multipeer-connectivity/
- A simpler example: https://www.hackingwithswift.com/example-code/system/how-to-create-a-peer-to-peer-network-using-the-multipeer-connectivity-framework

### The singleton pattern implementation:

**The Housekeeping items**

1. Singleton pattern Class MPCManager that:
* sets up both a MCNearbyServiceAdvertiser and MCNearbyServiceBrowser (so any device can add as a host or client)
* sets up localPeerID and serviceType
* keeps a list of devices
* stores MCPeerID of each device in UserDefaults
* for each device, can store peerID in UserDefaults using NSKeyedArchiver and retrieve it using NSKeyedUnarchiver (says "This is important, and failure to cache it in some way can cause obscure bugs farther down the line.")
* sets advertiser and browser delegates to self (?)

2. Device class, which keeps track of what devices have been discovered and what their state is:
* each device has peerID, session, name and state (which is the session state, and initialised to notConnected)
* has a function invite, which calls browser.invitePeer (where does browser come from? where does invitePeer function come from?)

3. Adds a method to MPCManager that creates devices as they are discovered and tracks them in the devices array. The method takes MCPeerID, looks for an existing device with that ID, and returns it if found or creates a new one and adds to the device array

4. A method in MPCSession class that handles incoming delegate calls from advertisers - it connects those devices

5. A method in Device class that creates the MCSession

6. A method that triggers an invitation when the browser discovers an advertiser. This is done via extension to MPCManager (what is an extension in Swift?) (FYI you can set this up to filter for only certain devices based on what info they sent about themselves).

**Steps to connect devices**

7. To start the browser and the advertiser, in the App delegate's didFinishLaunching method or somewhere else that's appropriate (for us would there be a ViewController that handles a "Invite Other Players" screen and another one that handles "Join a Game" screen?) add a start() method that starts both

8. Add handlers to handle responses to invitations. This is done via extension to Device and has five functions didChange state, didReceive data, didReceive stream, didStartReceivingResourceWithName, and didFinishReceivingResourceWithName).

9. The important one is session(_:peer:didChangeState:) - it's used whenever a device transitions to a new state (notConnected, connecting, and connected) - we can use this so we can built a list of connected devices

10. Create 'struct Message: Codable' that keeps the message that is sent between devices. (MPS offers three options for sending messages. You can send: - a block of bytes (a data object), - a file, - can open a stream to the other device.  We will be using the first.

11. Add extension to device, that has a send function that send a message

12. Modify Device.session(_:didReceive:fromPeer)' code to receive the message

13. MPC doesn't function in the background, so in our MPCSession's `start()` method, we'll want to observe this notification and add code to handle it and shut down all our sessions.

### Another implementation:

1. Class (I'll call it MPCManager) for all the connectivity code, in which you:
* Import the MultipeerConnectivity module * Define a constant for the service type that will identify the service uniquely
* Create a MCPeerID - the displayName will be visible to other devices
* Instantiate a MCNearbyServiceAdvertiser to advertise the service
* Implement the MCNearbyServiceAdvertiserDelegate protocol and log the delegate events - this is done in an extension to MPCManager
* Start advertising the service when the object is created and stop advertising when the object is destroyed

2. Create an instance of that class (MPCManager) in the ViewController

3. Within MPCManager:
- Create an MCNearbyServiceBrowser to scan for the advertised service on other devices
- Implement the MCNearbyServiceBrowserDelegate protocol and log all the browser events

4. All devices will advertise the service and scan for the service at the same time. In 'extension MPCManager: MCSessionDelegate', create a lazy initialized session property to create a MCSession on demand and implement MCSessionDelegate protocol (these are the five session methods incl didReceive data, didReceive stream, etc)

5. Create 'extension MPCManager: MCSessionDelegate' that implements MCSessionDelegate

6. ... etc (out of energy for now)