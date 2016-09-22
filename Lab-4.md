**Name:** Wayne Aulner

**Class ID:** 2

**Question:** Assignment [requirements](https://dl.dropboxusercontent.com/u/375355/CS5551-Fall2016/Tutorial4/CS5551-Lab4.pdf)

**Solution:**
For this lab I built an Android application that converts speech to text. The requirements for this lab didn't mandate that I had to hook into a 3rd party OAuth, such as Google or Facebook, so I just threw together a quick shell that assumed it would plug into some proprietary OAuth system at a future point. For the speech to text I used [Google RecognizerIntent API](https://developer.android.com/reference/android/speech/RecognizerIntent.html).

## Mockups
***
The first thing the user would see is the login page:

![Login](CS5551-Labs/lab_4/Documentation/lab-4_index.pdf)

Once they are logged in they would push the microphone and say what they wanted converted to text.

![Speech To Text](CS5551-Labs/lab_4/Documentation/lab-4_speech_to_text.pdf)

They would speak into their phone

![Say Something](CS5551-Labs/lab_4/Documentation/lab-4_say_something.pdf)

And the text would be displayed to the screen
![Text](CS5551-Labs/lab_4/Documentation/lab-4_text.pdf)


## Screen Shots
***
The first thing the user would see

As an example, if the user chose the route from Kansas City, MO to Chicago, IL and the temperature in Kansas City is 80.5 and the temperature in Chicago is 73.4; and the distance between the two cities is 510 miles; and the travel time in an car is 7 hours and 34 minutes. The **text-to-speech** would be **"The temperature in Kansas City is  80.5°, and the temperature in Chicago is 73.4°. The distance between these two cities is 510 mi, and your estimated travel time, by car, is 7 hours 34 mins."**
* I used the following APIs:
  * [Google OAuth API](https://developers.google.com/identity/protocols/OAuth2WebServer)
  * [Google Maps Javascript API](https://console.developers.google.com/apis/api/maps_backend/overview?project=my-project-1472773032945&duration=PT1H)
  * [Google Maps Distance Matrix API](https://console.developers.google.com/apis/api/distance_matrix_backend/overview?project=my-project-1472773032945&duration=PT1H&pli=1)
  * [Weather Underground API](https://www.wunderground.com/weather/api/d/docs)
  * [ResponsiveVoice.js API](http://responsivevoice.org/api/)
* I used the [Express](https://expressjs.com/) Web Framework for [Node.js](https://nodejs.org/en/) and [Hogan-Express](https://www.npmjs.com/package/hogan-express) template engine.
* You can view my [Balsamiq](https://balsamiq.com/) wire frames [here](https://github.com/wa6c6/CS5551-Labs/blob/master/lab_3/Documentation/lab-3.pdf) as a .pdf:
* The following are the screen shots from the Web application.
  * [login](https://github.com/wa6c6/CS5551-Labs/blob/master/lab_3/Documentation/login.jpg)
  * [Google login](https://github.com/wa6c6/CS5551-Labs/blob/master/lab_3/Documentation/login-2.jpg)
  * [mashup](https://github.com/wa6c6/CS5551-Labs/blob/master/lab_3/Documentation/mashup.jpg)
  * [mashup 2](https://github.com/wa6c6/CS5551-Labs/blob/master/lab_3/Documentation/mashup-2.jpg)
  * [mashup 3](https://github.com/wa6c6/CS5551-Labs/blob/master/lab_3/Documentation/mashup-3.jpg)
