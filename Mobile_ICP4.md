Mobile ICP4

Aarthi Nagireddy 16292448

Class ID: 25

Task: 
Accessing the different hardware components of the Android system like camera, microphone, location and storage.

Code:

AndroidManifest.xml file

All the Permissions are defined in AndroidManifest file for this application to access camera, microphone, location and storage.

![image](https://github.com/aarthinagireddy/WebProgramming_2020Summer/blob/master/2020Summer-Mobile/Mobile_Lesson3/Screenprints/AndroidManifest.PNG)

API:

Below is the API documentation which has details on how to access earthquake API and perform custom searches for earthquake information using variety of parameters.

![image](https://github.com/aarthinagireddy/WebProgramming_2020Summer/blob/master/2020Summer-Mobile/Mobile_Lesson3/Screenprints/API_documentation.PNG)

JAVA Code: Used To define functionality of the android application.

EarthQuakeActivity

The API url is defined in this particular code and a new activity is launched by sending an earthquake uri intent.

![image](https://github.com/aarthinagireddy/WebProgramming_2020Summer/blob/master/2020Summer-Mobile/Mobile_Lesson3/Screenprints/EarthquakeActivity.PNG)

QueryUtils.

Below code Reads the data through the established URL connection and then store it in an JSONresponse as a string.
Later, this JSONresponse is parsed into JSON object to extract various values. Each earthquake object is added to the list and finally returned.

![image](https://github.com/aarthinagireddy/WebProgramming_2020Summer/blob/master/2020Summer-Mobile/Mobile_Lesson3/Screenprints/QueryUtils1.PNG)

![image](https://github.com/aarthinagireddy/WebProgramming_2020Summer/blob/master/2020Summer-Mobile/Mobile_Lesson3/Screenprints/QueryUtils2.PNG)

EarthquakeAdapter

Adapter converts data items into list items. 

![image](https://github.com/aarthinagireddy/WebProgramming_2020Summer/blob/master/2020Summer-Mobile/Mobile_Lesson3/Screenprints/EarthquakeAdapter.PNG)

Earthquake

![image](https://github.com/aarthinagireddy/WebProgramming_2020Summer/blob/master/2020Summer-Mobile/Mobile_Lesson3/Screenprints/Earthquake.PNG)


Layout Code: Used for layout and design of the android application.

Earthquake_activity Layout

The layout is in the form of list where the recent earthquakes are displayed as a list.

![image](https://github.com/aarthinagireddy/WebProgramming_2020Summer/blob/master/2020Summer-Mobile/Mobile_Lesson3/Screenprints/earthquake_activity_layout.PNG)

![image](https://github.com/aarthinagireddy/WebProgramming_2020Summer/blob/master/2020Summer-Mobile/Mobile_Lesson3/Screenprints/earthquake_list_layout.PNG)

![image](https://github.com/aarthinagireddy/WebProgramming_2020Summer/blob/master/2020Summer-Mobile/Mobile_Lesson3/Screenprints/earthquake_list_item_layout.PNG)

Output:

Below is the Earthquake Android App with an icon.

![image](https://github.com/aarthinagireddy/WebProgramming_2020Summer/blob/master/2020Summer-Mobile/Mobile_Lesson3/Screenprints/AndroidApplication.PNG)

Quake Report- Initial Display page

Below is the initial page displayed when the application is opened. 
It has list of earthquakes that happened recently. User can click on any of the earthquake in the list for more information.

![image](https://github.com/aarthinagireddy/WebProgramming_2020Summer/blob/master/2020Summer-Mobile/Mobile_Lesson3/Screenprints/Initial%20Page.PNG)

When user clicks on a particular item it gets navigated to USGS webpage which has information of the earthquake.

Below is the USGS page displaying the information of earthquake that user has clicked on.

![image](https://github.com/aarthinagireddy/WebProgramming_2020Summer/blob/master/2020Summer-Mobile/Mobile_Lesson3/Screenprints/Output2.PNG)


