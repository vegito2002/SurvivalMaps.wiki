## Summary of Progress

In this iteration, we focused on implementing a basic version of the algorithm to determine safest, middle, and quickest routes. We have allowed the user to view the map overlayed with crime data, color-coded as a heat map. We have Travis-CI integration with a build occurring on the JHU server. In addition, we changed the map display API to use the iOS based mapping as this allows for a png image overlay, while MapQuest did not. We have also moved preprocessing to the backend and were able to set up the Heroku deployment. 

*Note: Testing covers all public methods in SurvivalService. However, we have exceeded the number of monthly transactions to MapQuest to be able to test updateDB(), so testUpdateDB currently throws an error when called (but was previously working).*

We hope to accomplish the following portions for iterations 5-6 respectively:

### For iteration 5
* Setup and allow use of navigation frontend and backend
* Setup and allow use of premature Route Termination
* Allow for fuzzy user input, where app determines location/address from a generic name "E.g. Baltimore Airport"
* Map adjusts to time of navigation, altering algorithm accordingly
* Notifications when entering high crime zone based on current location services
* Drop pin to select location

### Iteration 6
* Fix and finalize any remaining bugs
* Finalize code documentation