**Name:** Wayne Aulner

**Class ID:** 2

**Question:** Assignment [requirements](https://dl.dropboxusercontent.com/u/375355/cs5551-fall2016/Tutorial3/CS5551-Lab3.pdf)

**Solution:**

For this lab I built upon my previous lab and added the required Google OAuth 2.0 authentication API. Additionally I added the Google Distance Matrix API to calculate the distance and duration of the users chosen route. Finally, I added the [ResponsiveVoice.js](http://responsivevoice.org/api/) API to convert the chosen route information (temperatures, route distance and travel duration by car) in to speech.

* I used the [Express](https://expressjs.com/) Web Framework for [Node.js](https://nodejs.org/en/) and [Hogan-Express](https://www.npmjs.com/package/hogan-express) template engine.
* I used the following APIs:
  * [Google OAuth API](https://developers.google.com/identity/protocols/OAuth2WebServer)
  * [Google Maps Javascript API](https://console.developers.google.com/apis/api/maps_backend/overview?project=my-project-1472773032945&duration=PT1H)
  * [Google Maps Distance Matrix API](https://console.developers.google.com/apis/api/distance_matrix_backend/overview?project=my-project-1472773032945&duration=PT1H&pli=1)
  * [Weather Underground API](https://www.wunderground.com/weather/api/d/docs)
  * [ResponsiveVoice.js API](http://responsivevoice.org/api/)
* You can view my [Balsamiq](https://balsamiq.com/) wire frames [here](https://github.com/wa6c6/CS5551-Labs/blob/master/lab_3/Documentation/lab-3.pdf) as a .pdf:
* The following are the screen shots from the Web application.
  * [login](https://github.com/wa6c6/CS5551-Labs/blob/master/lab_3/Documentation/login.jpg)
  * [Google login](https://github.com/wa6c6/CS5551-Labs/blob/master/lab_3/Documentation/login-2.jpg)
  * [mashup](https://github.com/wa6c6/CS5551-Labs/blob/master/lab_3/Documentation/mashup.jpg)
  * [mashup 2](https://github.com/wa6c6/CS5551-Labs/blob/master/lab_3/Documentation/mashup-2.jpg)
  * [mashup 3](https://github.com/wa6c6/CS5551-Labs/blob/master/lab_3/Documentation/mashup-3.jpg)