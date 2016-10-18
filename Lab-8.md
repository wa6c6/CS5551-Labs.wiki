**Name:** Wayne Aulner

**Class ID:** 2

**Question:** Lab 8 requirements can be found [here](https://dl.dropboxusercontent.com/u/375355/cs5551-fall2016/Tutorial8/CS5551-Lab8.pdf).

**Solution:**
As instructed in the requirements I created two REST services and a client that aggregates the results from a call to each of them. Additionally I wrote 5 JUnits each for the REST service.
* REST Service-A - Takes in a string parameter, calls a function that counts the consonants (case insensitive) in the string and returns that in a JSON object. For example if "waYnE" is passed in the resulting JSON object would be:
** "{ consonantCount: 3}"

The REST services I wrote are Service-A and Service-B, and both respond with **JSON** objects.  **Service-A** has two endpoints, the default returns the JSON object "{ value: 'Hello' }" and the other takes in a string parameter, passed in on the URL by the user, and simply returns that value back to the user. For instance, if the user added "../boomerang" to the URL the response would be a JSON object { value: 'boomerang' }.  **Service-B** also has two endpoints, the default returns the JSON object "{ value: 'World!' }" and the other also returns a string parameter, passed in on the URL by the user, just like Service-A.  The client I wrote simply makes a call to each of these REST services, without a URL parameter, and aggregates the JSON responses. 

* I used [WebSphere Liberty](https://developer.ibm.com/wasdev/websphere-liberty/) for the **REST Services**, as was demonstrated in class in the tutorial.
* For the **client** I used the [Express](https://expressjs.com/) Web Framework for [Node.js](https://nodejs.org/en/), the [Hogan-Express](https://www.npmjs.com/package/hogan-express) template engine, and [REST Client for Node.js](https://www.npmjs.com/package/node-rest-client) to make the REST calls.

## Mockups
***
_**Service A:**_
![default](https://github.com/wa6c6/CS5551-Labs/blob/master/lab-8/Documentation/mock-service-a.png)

_**Service B:**_
![default](https://github.com/wa6c6/CS5551-Labs/blob/master/lab-8/Documentation/mock-service-b.png)

_**Client:**_
![default](https://github.com/wa6c6/CS5551-Labs/blob/master/lab-8/Documentation/mock-client.png)

## Screen Shots
***

_**Service A:**_
![default](https://github.com/wa6c6/CS5551-Labs/blob/master/lab-8/Documentation/service-a.png)

_**Service B:**_
![default](https://github.com/wa6c6/CS5551-Labs/blob/master/lab-8/Documentation/service-b.png)

_**Client:**_
![default](https://github.com/wa6c6/CS5551-Labs/blob/master/lab-8/Documentation/client.png)
