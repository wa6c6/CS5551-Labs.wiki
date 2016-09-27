**Name:** Wayne Aulner

**Class ID:** 2

**Question:** Lab 2 requirements can be found [here](https://dl.dropboxusercontent.com/u/375355/cs5551-fall2016/Tutorial2/CS5551-Lab2.pdf).

**Solution:** 
For this lab I built a simple web app that allows a user to enter in a start and end location, map out a route (using the Google maps API), and display the temperatures each location. Additionally a registration page was created that uses HTML5 Local Storage to persist the data locally within the user's browser.

* I used the [Express](https://expressjs.com/) Web Framework for [Node.js](https://nodejs.org/en/) and [Hogan-Express](https://www.npmjs.com/package/hogan-express) template engine.
* I used the following APIs:
  * [Google Maps Javascript API](https://console.developers.google.com/apis/api/maps_backend/overview?project=my-project-1472773032945&duration=PT1H)
  * [Weather Underground API](https://www.wunderground.com/weather/api/d/docs)

## Mockups
***
The first thing the user would see is the login page:
![login](https://github.com/wa6c6/CS5551-Labs/blob/master/lab_2/Documentation/mockup-login.png)

If the user chooses the "Register" button they will be directed to the register page where they will be prompted to enter some basic information (stored in HTML5 Local Storage):
![register](https://github.com/wa6c6/CS5551-Labs/blob/master/lab_2/Documentation/mockup-register.png)

If the user chooses the "Login" button they will be directed to the maps page and prompted to enter a start an end locations: 
![home](https://github.com/wa6c6/CS5551-Labs/blob/master/lab_2/Documentation/mockup-home.png)

The user will see the route from their start to their destination location, along with the temperatures at each point:
![home route](https://github.com/wa6c6/CS5551-Labs/blob/master/lab_2/Documentation/mockup-home-route.png)

## Screen Shots
***
_**Login:**_
![login](https://github.com/wa6c6/CS5551-Labs/blob/master/lab_2/Documentation/login.jpg)

_**Register:**_
![register](https://github.com/wa6c6/CS5551-Labs/blob/master/lab_2/Documentation/registration.jpg)

_**Enter Start and End locations and click "Submit":**_
![home](https://github.com/wa6c6/CS5551-Labs/blob/master/lab_2/Documentation/home.jpg)