## Overview
Example projects depicts how predict.io SDK works and also how predict.io should be integrated in your App. These example Apps list all events received from the predict.io SDK, this Apps can be used to test and verify the SDK performance and accuracy.

## User interface
The Sample app should have two tabs named delegate and notifications. In delegate tab the event data is received using delegate (one should implement PredictIO protocol in order to do so, for most of the cases this would be optimal way of to receive the events from the SDK. However, in notification tab the event data is received via notifications which are broadcasted by the SDK, this offer flexibility in integration. 

If you click on any SDK event app go to the detail of that event and show location of that event on map. In table view cell name and time of event is shown when that event happened.

## Running and Testing
On your first launch of the Example App you will see an empty table view, on top-right corner there should be a button labeled 'Start', press this button to activate the SDK. The SDK will verify your API key and then will start gather data to give your precise results with minimum battery usage. 

There are two possibilities to test the predict.io Example Apps

* Using iOS Simulator
* Using iOS device
### Using Simulator
When you run Example App on the Simulator, go to the menu bar. Select Debug > Location > Freeway Drive. By doing this you can simulate real time GPS data that is recieved when user in driving some vehicle on a high way, you should see the departure event on the App in a minute or so. If you want to get the arrival event go to menu bar click Debug > Location > Apple, you should get arrival event in a minute or so after predict.io validates your trip i.e. distance travelled and duration.
### Using Device
Start the Example App on your iPhone, put it in your pocket or place at the dash board. Get to your vehicle and start driving, you should get the departure event on the App in few minutes. Just drive around and then park your vehicle. After predict.io validates your trip i.e. distance travelled and duration, it will send you arrival event.

*Before you build and run the Example projects, make sure you set your API key in PredictIOService class.*