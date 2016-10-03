## Overview
Sample project represents how predict.io SDK works and also how to use predict.io events. predict.io detects user current condition by using mobile sensors data, that data stays secure on user device. Sample project get events from predict.io library and these events data is persist in local database using CoreData. On top right corner there is a button that handles the start and stop of predict.io SDK.

## User interface
Sample app have two tabs named delegate and notifications. In delegate tab events data is received using delegate and in notification tab using notifications. When ever you click on SDK event app go to the detail of that event and show location of that event on map. In table view cell name and time of event is shown when that event happened.

## Running and Testing
When you open your app for the first time button on the top right of the screen is showing text "start". press that button and you will be authenticated from predict.io server. When you authenticated from predict.io server you can start testing sample app. Sample app testing can be done in following way
* Using Simulator
* Using device
### Using Simulator
When you start sample app on Simulator go to the menu bar click Debug -> Location -> Freeway Drive by doing this you are simulated to move in a free way and you will get the departure event. if you want to get the arrival event go to menu bar click Debug -> Location -> Apple, since now you are at stationary position predict.io detect your condition and send arrived call back.
### Using Device
On device just start predict.io from top right corner and when you start trip predict.io gets the event and show them on table view. If you want to see the more info about the event click on the event you will see the location of event.
