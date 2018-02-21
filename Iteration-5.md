## Summary of Progress

In this iteration, we focused on improving our basic algorithm to generate safest, middle, and quickest routes. We now take into consideration the severity of the crime as well as population data. The map adjusts to the time of navigation, altering the algorithm accordingly. Navigation is now incorporated into the app. Testing has been fixed to no longer rely on third-party factors. We have also refactored the code (see below).

We looked further into doing map backend processing and walked through some implementations of doing this, talking through the design of what this might look like (e.g. representing it as a graph and using some sort of graph search algorithm to do a path planning). That being said, we're still having trouble getting the intersections themselves (vertices), which would be the nodes of the graph. If there's a way to work around that, it's totally a possibility. 

### Refactoring
* Created a MapQuestHandler class for all calls to the MapQuest API to follow the single responsibility principle (SRP). 

* We noticed that the code had the 'God class' smell where much of the work was done in SurvivalService, with other classes, like Crime, holding data (God Class Principle). To fix this, we moved a number of the methods to other classes, to make the balance of work more equal. 

* We also noticed we had some classes which had duplicated code or code which we really didn't need any more (e.g. Crime and CrimePoint). We went ahead and deleted this duplicate code (Don't Repeat Yourself)

We hope to accomplish the following for the last iteration:

### Iteration 6
* Setup and allow use of premature Route Termination
* Allow for fuzzy user input, where app determines location/address from a generic name "E.g. Baltimore Airport"
* Notifications when entering high crime zone based on current location services
* Drop pin to select location
* Fix and finalize any remaining bugs
* Finalize code documentation