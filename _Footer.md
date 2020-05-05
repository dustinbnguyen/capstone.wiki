# Design Process
***

In the early stage of the project, we picked a specific route from a close off-campus location to an on-campus building that is relatively far. Firstly we used the existing navigation tool such as the google map to plan a path and followed the path we could get the actual time it takes. Then we incorporated the floor plan information to add paths inside the buildings to create shortcuts. Using the short-cut navigation, we could get the other time record. The difference between two times indicated if the short-cut path is actually faster than the regular path.

***
      
The first study led to the result that the previous project idea could not be finished within the given time. In order to perform the short-cut navigation, the indoor map data was required. Since the data was not provided by the Texas A&M University, it needed to be gathered by us which would take longer than our expectation to finish the project.

***

The project idea we eventually adapted was to provide the information of the buildings around a user by using the compass and the location data. Before adding the map data to the final application, we created a simple application showing the location and the compass data only. The application helped us to understand how to work with the data we need using swift.

***

After we could use the simple application successfully, we applied the user interface to the application and added several features to it. One feature was to find the name of a building that was in front of the user. To achieve this, we calculated the bearing angle between the user's location and the building's location, then compared the angle with the user's heading data. The other feature was to read the result to the user. When the user pressed the stop button, the result would be sent to the function which was constructed using AVFoundation framework.


***
The application now can display the name of the building which is in front of the user and read the name when the user clicks "STOP"