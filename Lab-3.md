**Name:** Wayne Aulner

**Class ID:** 2

**Question:** Lab 3 requirements can be found [here](https://dl.dropboxusercontent.com/u/375355/cs5551-fall2016/Tutorial3/CS5551-Lab3.pdf).

**Solution:**
For this lab I built upon my previous lab and added the required Google OAuth 2.0 authentication API. Additionally I added the [Google Distance Matrix API](https://console.developers.google.com/apis/api/distance_matrix_backend/overview?project=my-project-1472773032945&duration=PT1H&pli=1) to calculate the distance and duration of the users chosen route. Finally, I added the [ResponsiveVoice.js](http://responsivevoice.org/api/) API to convert the chosen route information (temperatures, route distance and travel duration by car) in to speech.

As an example, if the user chose the route from Kansas City, MO to Chicago, IL and the temperature in Kansas City is 80.5 and the temperature in Chicago is 73.4; and the distance between the two cities is 510 miles; and the travel time in an car is 7 hours and 34 minutes. The **text-to-speech** would be **"The temperature in Kansas City is  80.5°, and the temperature in Chicago is 73.4°. The distance between these two cities is 510 mi, and your estimated travel time, by car, is 7 hours 34 mins."**
* I used the [Express](https://expressjs.com/) Web Framework for [Node.js](https://nodejs.org/en/) and [Hogan-Express](https://www.npmjs.com/package/hogan-express) template engine.
* I used the following APIs:
  * [Google OAuth API](https://developers.google.com/identity/protocols/OAuth2WebServer)
  * [Google Maps Javascript API](https://console.developers.google.com/apis/api/maps_backend/overview?project=my-project-1472773032945&duration=PT1H)
  * [Google Maps Distance Matrix API](https://console.developers.google.com/apis/api/distance_matrix_backend/overview?project=my-project-1472773032945&duration=PT1H&pli=1)
  * [Weather Underground API](https://www.wunderground.com/weather/api/d/docs)
  * [ResponsiveVoice.js API](http://responsivevoice.org/api/)

## Mockups
***

The first thing the user would see is the login page:
![login](https://github.com/wa6c6/CS5551-Labs/blob/master/lab_3/Documentation/mockup-login.png)

The user will need to enter their Google username/password:
![login](https://github.com/wa6c6/CS5551-Labs/blob/master/lab_3/Documentation/mockup-google-login.png)

The user can enter a start and end location on the Google map:
![login](https://github.com/wa6c6/CS5551-Labs/blob/master/lab_3/Documentation/mockup-mashup.png)

The user can click "Text-To-Speech" to here the temperatures at the start and end locations, the distance between between the location in miles, and the approximate travel time by car:
![login](https://github.com/wa6c6/CS5551-Labs/blob/master/lab_3/Documentation/mockup-mashup-tts.png)

## Screen Shots
***
_**Login:**_
![login](https://github.com/wa6c6/CS5551-Labs/blob/master/lab_3/Documentation/login.jpg)

_**Enter your Google username/password:**_
![Google login](https://github.com/wa6c6/CS5551-Labs/blob/master/lab_3/Documentation/login-2.jpg)

_**Mashup Page:**_
![mashup](https://github.com/wa6c6/CS5551-Labs/blob/master/lab_3/Documentation/mashup.jpg)

_**Enter your start and end locations:**_
![mashup 2](https://github.com/wa6c6/CS5551-Labs/blob/master/lab_3/Documentation/mashup-2.jpg)

_**Click on "Text-To-Speech" button to hear the temperature at your start and end locations, distance between them, and the estimated travel time by car:**_
![mashup 3](https://github.com/wa6c6/CS5551-Labs/blob/master/lab_3/Documentation/mashup-3.jpg)
