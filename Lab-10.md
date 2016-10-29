**Name:** Wayne Aulner

**Class ID:** 2

**Question:** Lab 10 requirements can be found [here](https://www.dropbox.com/s/gwqyfrwgkwig1g1/CS5551_Lab10.docx?dl=0).

**Solution:**
I created a REST service, and deployed it to the [AWS Elastic Beanstalk](https://aws.amazon.com/elasticbeanstalk/), that performs CRUD operations on a MongoDB instance.  I have a single "user" collection, in the MongoDB, that stores BSON documents containing user information, things like first name, last name etc.
 
**REST Service**
The REST service I built leverages the [Node.js](https://nodejs.org/en/), and [Express](https://www.npmjs.com/package/express) framework. I used [mongoDB](https://www.npmjs.com/package/mongodb) as the Node.js Mongo DB driver, as it is the "offical" driver from Mongo.

**Work Flow**
1. Registered User
If the user is registered they need to simply enter their username and password and click login.  The rest service will authenticate them and if they are not registered they will be directed to a registration page.  If they are registered they will be taken to a page that lists all users in the mongoDB.  From this user page they can click on anyone and they will be taken to the user details.  From here they can update the user, delete the user or go back to the list of users.

2. Un-Registered User
The user can either click on the like to sign up, in which case they will be directed to the register page, or they can try to enter a username and password.  The REST will try to authenticate them but since they don't exist in the DB it will redirect the user to the registration page. Once they are registered they will be taken to the users page, which lists all the users, and from there the functionality is the same as for a registered user.


## Mockups
***
The first thing the user would see is the **Home** page:

![Home](https://github.com/wa6c6/CS5551-Labs/blob/master/lab_9/Documentation/mock-home.png)

To translate to Spanish the user just needs to enter the word or phrase and click **Translate to Spanish**:

![translate](https://github.com/wa6c6/CS5551-Labs/blob/master/lab_9/Documentation/mock-translate.png)

If the user enters a "bad" word it will appear as a series of "\*" in the output:

![translate-bad](https://github.com/wa6c6/CS5551-Labs/blob/master/lab_9/Documentation/mock-translate-bad-word.png)

## Screen Shots
***

![Home](https://github.com/wa6c6/CS5551-Labs/blob/master/lab_9/Documentation/home.png)

_**Translate:**_

![translate](https://github.com/wa6c6/CS5551-Labs/blob/master/lab_9/Documentation/translate.png)

_**Translate Bad Word:**_

![translate-bad](https://github.com/wa6c6/CS5551-Labs/blob/master/lab_9/Documentation/translate-bad-word.png)