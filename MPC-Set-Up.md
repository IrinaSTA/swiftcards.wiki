There are different ways to set it up. 
Here is a singleton pattern: https://www.toptal.com/ios/collusion-ios-multipeerconnectivity
Not a singleton pattern: https://www.ralfebert.de/ios/tutorials/multipeer-connectivity/
A simpler example: https://www.hackingwithswift.com/example-code/system/how-to-create-a-peer-to-peer-network-using-the-multipeer-connectivity-framework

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