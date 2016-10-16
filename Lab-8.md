**Name:** Wayne Aulner

**Class ID:** 2

**Question:** Lab 8 requirements can be found [here](https://dl.dropboxusercontent.com/u/375355/cs5551-fall2016/Tutorial8/CS5551-Lab8.pdf).

**Solution:**
As instructed in the requirements I created two REST services and a client that aggregates the results from a call to each of them. Additionally I wrote two JUnits each for the REST services.

The REST services I wrote are named Service-A and Service-B, both respond with **JSON** objects.  **Service-A** has two endpoints, the default returns the JSON object "{ value: 'Hello' }" and the other takes in a string parameter on the URL and simply returns that value back to the user, for instance if they passed in "../boomerang" the response would be a JSON object { value: 'boomerang' }.  **Service-B** is also has two endpoints, the default returns the JSON object "{ value: 'World!' }" and the other also simply returns a string parameter on the URL back to the user just like Service-A.  The client I wrote simply makes a call to each of these REST services, without a URL parameter, and aggregates the JSON responses. 

* I used [WebSphere Liberty](https://developer.ibm.com/wasdev/websphere-liberty/) for the **REST Services**, as was demonstrated in class in the tutorial.
* For the **client** I used the [Express](https://expressjs.com/) Web Framework for [Node.js](https://nodejs.org/en/), the [Hogan-Express](https://www.npmjs.com/package/hogan-express) template engine, and [REST Client for Node.js](https://www.npmjs.com/package/node-rest-client) to make the REST calls.

## Mockups
***
_**Service A:**_
![login](https://github.com/wa6c6/CS5551-Labs/blob/master/lab_3/Documentation/login.jpg)

_**Login:**_
![login](https://github.com/wa6c6/CS5551-Labs/blob/master/lab_3/Documentation/login.jpg)

_**Login:**_
![login](https://github.com/wa6c6/CS5551-Labs/blob/master/lab_3/Documentation/login.jpg)

## Screen Shots
***