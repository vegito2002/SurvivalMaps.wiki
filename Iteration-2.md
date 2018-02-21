# Survival Maps App

## Updated Feature List

#### Key Features
* Crime Map
* Routing Services
* Voice Navigation
* Premature Route Termination
* Fuzzy user input and app provide candidate locations
* Safest vs. Quickest Route

#### Extended Features
* Map Adjusts to Time of Navigation
* Notifications When Entering High Crime Zone
* Drop pin to select location.

*For specific descriptions of features see [Iteration 1](https://github.com/cc941201/SurvivalMaps/wiki/Iteration-1)*

## GUI Sketches

#### Push Access
On first time use, app displays a pop-up which asks the pedestrian to give it push notification access.

![](https://d0g.cc/SurvivalMaps/wiki/oose_it2Push Access.jpg)

#### Crime Map
Home page with bird's eye map view of color-coded streets based on crime rates at current time of day.

Clicking the text fields leads to Enter Location screen.

![](https://d0g.cc/SurvivalMaps/wiki/oose_it1Crime%20Map.jpg) 

#### Enter Location
Pedestrian inputs their current address or destination.

![](https://d0g.cc/SurvivalMaps/wiki/oose_it1Choose%20Location.jpg)

#### Routing Services - Safe Option
Pedestrian has the option to choose the safest route using the Safe-Quick slider. 
The green start button starts navigation in the Navigation View screen.

![](https://d0g.cc/SurvivalMaps/wiki/oose_it1Safe%20Route.jpg)

#### Routing Services - Quickest Option
Pedestrian has the option to generate the quickest route. (Middle selection in the slider weighs both options evenly)
The green start button starts navigation in the Navigation View screen.

![](https://d0g.cc/SurvivalMaps/wiki/oose_it1Quick%20Route.jpg)

#### Navigation View
Map view zooms into current street during navigation. 
Pedestrian has the option to turn the voice navigation on or off by pressing the 'mute' button in the bottom right. 
Pedestrian has the option to terminate navigation prematurely by pressing the X button on the bottom left and return to the Crime Map screen.

![](https://d0g.cc/SurvivalMaps/wiki/oose_it1Navigation.jpg)

#### Push Notifications
Pedestrian will get a push notification when entering a high crime zone.

![](https://d0g.cc/SurvivalMaps/wiki/oose_it1Push%20Notification%20Navigation.jpg)

#### Background Push Notifications
Pedestrian will receive push notifications when entering a high crime zone while the app is running in the background.

![](https://d0g.cc/SurvivalMaps/wiki/oose_it1Push%20Notification%20Lock%20Screen.jpg)

## Class Diagram

### Swift Front End UML Diagram

![](https://d0g.cc/SurvivalMaps/wiki/Frontend%20UML%20Diagram.png)

### Java Back End UML Diagram

![](https://d0g.cc/SurvivalMaps/wiki/Backend%20UML%20Diagram.png)

## Architecture

### Component Diagram
![](https://d0g.cc/SurvivalMaps/wiki/Screenshot%202016-10-17%2017.22.01.png)
### Deployment Diagram
![](https://d0g.cc/SurvivalMaps/wiki/Screenshot%202016-10-17%2017.15.12.png)
### Overall Description
   As shown in the diagram, we allow the app on the iOS device of the user to have access to MapQuestMaps, communicating using Protobuf-Swift. The app also need to have access to all data on the server so that we can:
* Make the navigation results more customized, especially more safely customized.
* Allow the user to view data in various intended representation forms, including heat map, etc.


In the server, we first use a certain function unit to preprocess the data obtained from our Crime Data Source. The prepared data would be accessible to every component within the server node, including Crime Data point, Block, Crime Map and Route. With these data processed, we will be able to fulfill the promised functionalities in the feature list, including heat map displaying, safe navigation etc. In general, the server retrieves data from the source, preprocess them, and provide access and support for the iOS app.
   The server will be built using the framework of SparkJava. The database part would be implemented using MariaDB. The communication between them would be in the format of Protobuf-Java.

### Interaction Description

Here are the details of the API of back-end server. All of the body data between iOS app and server is in Protobuf format. 

#### Retrieve LinkIDs to Avoid: iOS App → Server
* GET: `/v1/avoidLinkIds?fromLat=38.987194&toLat=39.004611&fromLng=-76.945999&toLng=-76.875671`
* Success Response: 
`{
  "red": [39503765,39571806,39572844,39664759],
  "yellow": [39303826,39330884,39370877,39484084,39530425,39643466,39643812,39646304,39651557,39659946,39667437]
}`

#### Display Heat Map: iOS App → Server
* GET: `/v1/heatmap?lat=39&lng=76&zoom=12`
* Success Response: transparent png overlay

#### Calculate Route: iOS App → MapQuest
* GET: `http://www.mapquestapi.com/directions/v2/route?key=KEY&from=38.987194,-76.945999&to=39.004611,-76.875671&routeType=pedestrian&mustAvoidLinkIds=39503765,39571806&tryAvoidLinkIds=39303826`
* Success Response: route detail and session ID

#### Get Route Shape: iOS App → MapQuest
* GET: `http://www.mapquestapi.com/directions/v2/routeshape?key=KEY&sessionId=ID&fullShape=true`
* Success Response: list of coordinates

#### Retrieve LinkIDs to Avoid: Server → Database
* `SELECT linkId, COUNT(linkId) AS count FROM crimes WHERE latitude >= :fromLat AND latitude <= :toLat AND longitude >= :fromLng AND longitude <= :toLng GROUP BY linkId`

#### Retrieve LinkIDs for Coordinate: Preprocessing → MapQuest
* GET: `http://www.mapquestapi.com/directions/v2/findlinkid?key=KEY&lat=LATITUDE&lng=LONGITUDE`
* Success Response: link ID

### Corrections of Iteration 1 issues
Added specification of implementation:
* SparkJava and MariaDB on the server side.
* Swift on the iOS client side.

## Use-cases


**Pedestrian Views Map of Current Location**

1. Pedestrian opens downloaded app

1. Pedestrian views map which auto-starts at current location, or last location if location services is disabled

1. The app's 'Map View' displays a crime map based on pedestrian's current location with nearby streets colored red, yellow, or green.


**Pedestrian Views Map Near Current Location**

1. Pedestrian opens downloaded app

1. Pedestrian views map which auto-starts at current location, or last location if location services is disabled

1. The app's 'Map View' displays a crime map based on pedestrian's current location with nearby streets colored red, yellow, or green.

1. Pedestrian moves screen around with fingers to view crime map of different areas as (s)he navigates with fingers

1. App processes retrieved crime data records to generate street danger colors (red, yellow, or green)


**Pedestrian Views Map Near Given Address or Location**

1. Pedestrian opens downloaded app

1. Pedestrian views map which auto-starts at current location, or last location if location services is disabled

1. The app's 'Map View' displays a crime map based on pedestrian's current location with nearby streets colored red, yellow, or green.

1. Pedestrian types desired address or location into the origination field

1. App displays map near that address and processes retrieved crime data records to generate street danger colors (red, yellow, or green) nearby


**Pedestrian Views Map Near Unrecognizable Address**

1. Pedestrian opens downloaded app

1. Pedestrian views map which auto-starts at current location, or last location if location services is disabled

1. The app's 'Map View' displays a crime map based on pedestrian's current location with nearby streets colored red, yellow, or green.

1. Pedestrian types desired address or location into the origination field

1. If address is unrecognizable, app does not move and remains at current location, signaling unrecognized location


**Pedestrian Zooms In/Out While Viewing Map**

1. Pedestrian opens downloaded app

1. Pedestrian views map which auto-starts at current location, or last location if location services is disabled

1. Pedestrian zooms in and out of screen with pinching motion with fingers to view more or less of the crime map on the screen

1. As pedestrian navigates, app processes retrieved crime data records to generate street danger colors (red, yellow, or green)


**Pedestrian Turns On Notifications on First Usage**

1. Pedestrian opens newly downloaded app

1. App displays a pop-up which asks the pedestrian to give it push notification access

1. Pedestrian grants app push notification access 


**Pedestrian Turns On Notifications After First Usage**

1. Pedestrian navigates to 'Settings' in iOS (not our app), then to 'Survival Maps' app

1. Under 'Allow Survival Maps to Access' heading, pedestrian taps 'Notification' 

1. Pedestrian turns on notification by clicking 'Allow Notifications' so that slider is green


**Pedestrian Turns Off Notifications on First Usage**

1. Pedestrian opens newly downloaded app

1. App displays a pop-up which asks the pedestrian to give it push notification access

1. Pedestrian selects "Cancel" on the pop-up to prevent push notifications 


**Pedestrian Turns Off Notifications After First Usage**

1. Pedestrian navigates to 'Settings' in iOS (not our app), then to 'Survival Maps' app

1. Under 'Allow Survival Maps to Access' heading, pedestrian taps 'Notification' 

1. Pedestrian turns off notifications by clicking 'Allow Notifications', so that slider is greyed out


**Pedestrian Adjusts Notification Settings**

1. Pedestrian navigates to 'Settings' in iOS (not our app), then to 'Survival Maps' app

1. Under 'Allow Survival Maps to Access' heading, pedestrian taps 'Notification' 

1. Pedestrian selects whether the notifications should appear as banners or alerts, as well as whether they should appear in the notification center and/or lock screen, and with or without sounds


**Pedestrian Heads Into a High-Crime Area With App Running in Background**

1. Pedestrian walks into a high-crime area, defined as a street that is yellow or red

1. If pedestrian has push notifications enabled, pedestrian receives notification stating, "Warning: Entering a high crime zone area". If pedestrian does not have push notifications enabled, pedestrian will receive no notifications about the area, but can view its safety color on the map itself.

1. Notifications will show while the app is running in the background.


**Pedestrian Heads Into a High-Crime Area Without App Running in Background**

1. Pedestrian walks into a high-crime area, defined as a street that is yellow or red

1. Since app is not running in background, no notification will be pushed to the pedestrian, regardless of whether push notifications for the app are enabled or not. 

**Pedestrian Views Safety Levels of a Route**

1. In 'Map View', pedestrian types current address or starting location into the origination field or hits the current location to auto-populate current location 

1. Pedestrian types destination address or ending location into the destination field

1. Pedestrian slides the Quickest-Safest slider to indicate preference for safety of travel.

1. App generates suggested route based on pedestrian's input of preference of safety, origination, destination and current time.

1. App processes crime data records to generate street danger colors (red, yellow, or green) and identifies the safest route, and displays it, colored with danger levels 


**Pedestrian Navigates from Location A to Location B**

1. In 'Map View', pedestrian types current address or starting location into the origination field or hits the current location to auto-populate current location 

1. Pedestrian types destination address or ending location into the destination field

1. App processes crime data records to generate street danger colors (red, yellow, or green) and identifies the safest route, and displays it, colored with danger levels 

1. Pedestrian slides the Quickest-Safest slider to indicate preference for safety of travel.

1. App generates suggested route based on pedestrian's input of preference of safety, origination, destination and current time.

1. Pedestrian selects 'Navigate Now' button

1. App generates, displays, and narrates turn-by-turn instructions and sends them to screen based on pedestrian's current location on to route


**Pedestrian Goes Off Navigation Path**

1. In 'Map View', pedestrian types current address or starting location into the origination field or hits the current location to auto-populate current location 

1. Pedestrian types destination address or ending location into the destination field

1. App processes crime data records to generate street danger colors (red, yellow, or green) and identifies the safest route, and displays it, colored with danger levels 

1. Pedestrian slides the Quickest-Safest slider to indicate preference for safety of travel.

1. App generates suggested route based on pedestrian's input of preference of safety, origination, destination and current time.

1. Pedestrian selects 'Navigate Now' button

1. Pedestrian deviates from route

1. App narrates "Rerouting" and recalculates a new route from deviated location, using the pedestrian's initial route preferences.


**Pedestrian Modifies Safest vs. Quickest route**

1. In 'Map View', pedestrian types current address or starting location into the origination field or hits the current location to auto-populate current location 

1. Pedestrian types destination address or ending location into the destination field

1. App processes crime data records to generate street danger colors (red, yellow, or green) and identifies the safest route, and displays it, colored with danger levels 

1. Pedestrian slides the Quickest-Safest slider to indicate preference for safety of travel.

1. App generates suggested route based on pedestrian's input of preference of safety, origination, destination and current time.

1. Pedestrian selects 'Navigate Now' button

1. App generates, displays, and narrates turn-by-turn instructions and sends them to screen based on pedestrian's current location on to route


**Pedestrian Views Estimated Arrival Time**

1. In 'Map View', pedestrian types current address or starting location into the origination field or hits the current location to auto-populate current location 

1. Pedestrian types destination address or ending location into the destination field

1. App processes crime data records to generate street danger colors (red, yellow, or green) and identifies the safest route, and displays it, colored with danger levels 

1. Pedestrian slides the Quickest-Safest slider to indicate preference for safety of travel.

1. App displays estimated arrival time in 'Navigation View'.

1. App generates, displays, and narrates turn-by-turn instructions and sends them to screen based on pedestrian's current location on to route and updates arrival time accordingly


**Pedestrian Ends Navigation Prematurely**

1. In 'Map View', pedestrian types current address or starting location into the origination field or hits the current location to auto-populate current location 

1. Pedestrian types destination address or ending location into the destination field

1. App processes crime data records to generate street danger colors (red, yellow, or green) and identifies the safest route, and displays it, colored with danger levels 

1. Pedestrian slides the Quickest-Safest slider to indicate preference for safety of travel.

1. Pedestrian chooses to end navigation pre-maturely (before arriving at destination) by clicking the 'X' button

1. After the X button is clicked, the app stops turn-by-turn navigation and exiting 'Navigation View' (turning off voice navigation) and automatically switches to map view.


**Pedestrian Arrives at Destination**

1. In 'Map View', pedestrian types current address or starting location into the origination field or hits the current location to auto-populate current location 

1. Pedestrian types destination address or ending location into the destination field

1. App processes crime data records to generate street danger colors (red, yellow, or green) and identifies the safest route, and displays it, colored with danger levels 

1. Pedestrian slides the Quickest-Safest slider to indicate preference for safety of travel.

1. App generates suggested route based on pedestrian's input of preference of safety, origination, destination and current time.

1. Pedestrian selects 'Navigate Now' button

1. App generates, displays, and narrates turn-by-turn instructions and sends them to screen based on pedestrian's current location on to route

1. Pedestrian follows route and arrives to destination 

1. Upon arrival app ends 'Navigation Mode' and immediately switches to 'Map View' and narrates, "Arrived at location". 



**Pedestrian Lets App Run in Background**

1. Pedestrian opens app

1. If pedestrian feels unsafe and needs push notifications or needs to access other apps, pedestrian navigates to other apps by pressing the home buttom

1. A blue bar on the home screen appears, indicating the app is running in the background (a native iOS feature, not of our app specifically)

1. User knows the app is using her/his location in the background


## Code documentation
Generated with [jazzy](https://github.com/realm/jazzy) and Javadoc from the source code into the `gh-pages` branch.

* [App](https://d0g.cc/SurvivalMaps/jazzy/)
* [Server](https://d0g.cc/SurvivalMaps/Javadoc/)

## Prototyping
Please follow the links for details and compiling instructions.

* [App](https://github.com/cc941201/SurvivalMaps/tree/master/SurvivalApp)
* [Server](https://github.com/cc941201/SurvivalMaps/tree/master/Server)
* [Preprocessing](https://github.com/cc941201/SurvivalMaps/tree/master/CrimeDataProcessing)

## Iteration 1 Improvements

* How does the map get updated?

One major point you seemed to have left out is how your maps are being updated with crime data. Are you going to give police access to your app to post data? (In which case, they're another actor) Are the administrators supposed to manage this? Is this crowdsourced? Are you scraping data? You should specify this up front, since the first three need use cases and UI for, while the last one you're going to need to describe how that process is going to work.

**The map pulls data from CrimeBaltimore every week and updates the database accordingly. No external parties will have access to directly change the data, as all of our data originates from the verified CrimeBaltimore database, which is managed by the administrators. As such, the app isn't crowdsourced and the data is taken directly from CrimeBaltimore.com**

(-2 points)

* Use cases should be broken up

Your use cases are a little bulky, and they can be broken up more. They should be much more granular with some high-level behind-the-scenes technical details that need to happen, e.g. login process, user turns off push notifications, etc. You can definitely break up your main navigation use case into different cases for different situations, like "User launches navigation", "User goes off of path", "User heads into a high-crime area", etc. You might want to specify alternate paths for these as well.

**We updated the use cases (see above)**

(-8 points)

* No technology in your architecture

You need to specify what frontend/backend/database/APIs/tools you're using in your architecture section! I wouldn't know it was iOS if you didn't mention it elsewhere or if your UIs weren't iOS. What map API are you using? Do you know that it can do everything that you want it to, including voice and being able to create custom routes? (I guess you're using MapQuest, since it's in your diagrams) This is very important.

**(We specified this -- see above)**

(-6 points)