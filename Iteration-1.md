# SURVIVAL
A Navigation App

## Vision Statement
 
#### The Problem

Common navigation apps entirely disregard safety when generating routes. For example, a mainstream navigation app like Google Maps might provide the fastest route, albeit through an incredibly dangerous neighborhood. Common navigation apps also don't take into consideration the time of day at which a pedestrian is traveling at, as locations change in safety at different times of day; for example, a location that is perfectly safe at 2 pm may be quite dangerous at 2 am.  

#### Our Solution 

Our app aims to keep pedestrians safe while traveling between locations. 

In areas where crime remains a prominent issue, this app will be essential. Specifically, our mission is threefold:

1. Provide the pedestrian with a crime density heat map which allows them to visually see safe and unsafe areas.
1. Provide routing services via voice navigation and visual display which take into account past crime data, time of day and preference of safer vs. quicker route.
1. Alert the pedestrian when (s)he is in a high crime area. 

## Feature List

#### Overview of Features

1. Crime Map
1. Routing Services
1. Voice Navigation
1. Premature Route Termination
1. (E) Safest vs. Quickest Route
1. (E) Map Adjusts to Time of Navigation
1. (E) Notifications When Entering High Crime Zone

*(E) denotes extended feature*

#### Crime Map

* Pedestrian map view will color-code streets in shades of red, yellow, and green to determine which streets are safe to travel on. A green street signifies a street that is safe to walk on, as determined by the application. A red-colored street signifies a street that is a high-crime street while a yellow-colored street signifies a street that is not particularly safe but not particularly dangerous.
* The map will adjust the street colors to the time the pedestrian is using the application. As such, using the app at 2 pm would generate a different crime heat map than using the app at 2 am. 

#### Routing Services | Navigation View

* The pedestrian can input their current address or use the iOS ‘Current Location’ feature to find their current location.
* The pedestrian can move the map to view crime heat map of neighboring areas.
* The pedestrian can type a destination and view the route to the destination on a bird's eye map view.
* The pedestrian can select an option to navigate the map, which zooms into the current street and updates as they advance and turn.
* The map will adjust the routing services to the time the pedestrian is using the application. As such, using the app at 2 pm would generate a different route than that of a 2 am search.  
* If pedestrian deviates from the selected route, app generates voice notification and starts immediately recalculating new route from current location, with all other pedestrian's preferences unchanged.
* Upon arrival of the destination, app ends 'Navigation View' and immediately switches to 'Map View' and verbally states, "Arrived at location". 

#### Voice Navigation

* The pedestrian will have voice prompts and voice navigation which will guide the pedestrian via turn-by-turn navigation. As (s)he follows the map's route, it will narrate the path that needs to be taken. For example, "turn right on North Charles Street in 500 meters".
* The pedestrian will have the option to turn on or off the voice navigation as (s)he prefers, via the 'mute' button in the map view.

#### Premature Route Termination

The pedestrian will have an X button available to end turn-by-turn navigation and to exit 'Navigation View' (in the process turning off voice & street navigation). The app will automatically switch to map view after exiting the navigation view.

#### Safest vs. Quickest Route

* The pedestrian will have an option to determine a safe vs. quick route in the map view. This will be done via a slider the pedestrian can use (see below). The quickest route will weigh safety to a lesser degree, providing the fastest route to the pedestrian. The safest route will weigh the crime dots far more heavily, with a larger disregard for total time needed to get to a location. The option in the middle will adjust the algorithm to generate a route that is weighted 50% for the quickest route with 50% weight for safety.  

       Safest ___________Middle___________ Quickest

#### Notifications When Entering High Crime Zone 

* The pedestrian will get a push notification when (s)he enters a high crime zone. This notification will state, "Warning: Entering a high crime zone area". These notifications will show while the app is running in the background. 

## Actors

Pedestrian - the consumer using the app's features

Administrator - the developer's account to maintain app's functionality 

## UI Sketches

#### Crime Map
Home page with bird's eye map view of color-coded streets based on crime rates at current time of day.

Clicking the text fields leads to Enter Location screen.

![](https://d0g.cc/SurvivalMaps/wiki/oose_it1Crime%20Map.jpg) 

#### Enter Location
Pedestrian inputs their current address or destination.

![](https://d0g.cc/SurvivalMaps/wiki/oose_it1Choose%20Location.jpg)

#### Routing Services - Safe Option
Pedestrian has the option to choose the safest route using the Safe-Quick slider. 
The blue navigation button starts navigation in the Navigation View screen.

![](https://d0g.cc/SurvivalMaps/wiki/oose_it1Safe%20Route.jpg)

#### Routing Services - Quickest Option
Pedestrian has the option to generate the quickest route. (Middle selection in the slider weighs both options evenly)
The blue navigation button starts navigation in the Navigation View screen.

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

## Domain Model
![Domain Model Diagram](https://d0g.cc/SurvivalMaps/wiki/domain_model.png)

## Use Cases
### Pedestrian Uses Navigation
1. Pedestrian launches app and views map.
1. App gets pedestrian's current location via GPS data, and projects it into the FROM field as the pedestrian's default choice of origination.
1. Pedestrian can either use 'Current Location' option (described above) or enter in an address. 
1. Pedestrian enters destination address in the TO field.
1. Pedestrian slides the Quickest-Safest slider to indicate preference for safety of travel.
1. App generates suggested route based on pedestrian's input of preference of safety, origination, destination and current time.
1. App displays 'Navigation View' after clicking blue navigation button which displays route and starts voice navigation.
1. App displays estimated arrival time in 'Navigation View'.
1. If pedestrian chooses to end navigation pre-maturely (before arriving at destination), the pedestrian can click the 'X' button, stopping turn-by-turn navigation and exiting 'Navigation View' (turning off voice navigation). The app then switches to the map view.
1. If pedestrian deviates from the app's displayed route, the app will narrate "Rerouting" and the app will recalculate a new route from deviated location, using the pedestrian's initial route preferences.
1. Upon arrival of the destination, app ends 'Navigation Mode' and immediately switches to 'Map View' and verbally states, "Arrived at location". 

### Pedestrian Views Crime Map
1. Pedestrian launches app which displays 'Map View' - a crime map based on pedestrian's current location with nearby streets colored red, yellow, or green.
1. Pedestrian can change the origination address to view crime map of a different area or can move map with finger to see crime map in a different location. 
1. App processes retrieved crime data records to generate street danger colors (red, yellow, or green).

### Pedestrian Uses Dangerous Location Notification
1. Pedestrian receives a push notification when entering a red or yellow colored street. 
1. If the pedestrian does not want push notifications, they can turn notifications off in the phone's iOS Settings. 

## Architecture
* Spark of Java and MySQL on the server side.
* Swift on the client side.

### Component Diagram
![](https://d0g.cc/SurvivalMaps/wiki/Screenshot%202016-10-02%2022.53.24.png)
### Deployment Diagram
![](https://d0g.cc/SurvivalMaps/wiki/Screenshot%202016-10-02%2022.24.23.png)

## Miscellaneous Notes
Our prototype app name is 'Survival'. We give credit to Scott Smith for the idea.