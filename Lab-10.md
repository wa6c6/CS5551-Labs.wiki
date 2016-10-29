**Name:** Wayne Aulner

**Class ID:** 2

**Question:** Lab 10 requirements can be found [here](https://www.dropbox.com/s/gwqyfrwgkwig1g1/CS5551_Lab10.docx?dl=0).

**Solution:**
I created a REST service, and deployed it to the [AWS Elastic Beanstalk](https://aws.amazon.com/elasticbeanstalk/), that performs CRUD operations on a MongoDB instance.  I have a single "user" collection, in the MongoDB, that stores BSON documents containing user information, things like first name, last name etc.
 
**REST Service**

The REST service I built leverages the [Node.js](https://nodejs.org/en/), and [Express](https://www.npmjs.com/package/express) framework. I used [mongoDB](https://www.npmjs.com/package/mongodb) as the Node.js Mongo DB driver, as it is the "offical" driver from Mongo.

**Work Flow**

1. **Registered User** - If the user is registered they need to simply enter their username and password and click login.  The rest service will authenticate them and if they are not registered they will be directed to a registration page.  If they are registered they will be taken to a page that lists all users in the mongoDB.  From this user page they can click on anyone and they will be taken to the user details.  From here they can update the user, delete the user or go back to the list of users.

2. **Un-Registered User** - The user can either click on the like to sign up, in which case they will be directed to the register page, or they can try to enter a username and password.  The REST will try to authenticate them but since they don't exist in the DB it will redirect the user to the registration page. Once they are registered they will be taken to the users page, which lists all the users, and from there the functionality is the same as for a registered user.

**NOTE:**
All fields are update-able _**except**_ email and password.

## Mockups
***
The first thing the user would see is the _**Login**_ page.  From here the user can either login, if they are registered, or click the link to register if they are not.

![login](https://github.com/wa6c6/CS5551-Labs/blob/master/lab_10/Documentation/mock_login.png)

If the user enters an invalid _**password**_ they will see a _**Login Error**_ page.

![login](https://github.com/wa6c6/CS5551-Labs/blob/master/lab_10/Documentation/mock_login_error.png)

If the user is not registered or they enter a invalid username/password they will be directed to the _**Registration**_ page.

![register](https://github.com/wa6c6/CS5551-Labs/blob/master/lab_10/Documentation/mock_register.png)

Once a registered user logs in, or an unregistered user is registered, they will be directed to the _**Users**_ page, where they can view all the users in the DB:

![users](https://github.com/wa6c6/CS5551-Labs/blob/master/lab_10/Documentation/mock_users.png)

From the _**Users**_ page they can click on any user and view their _**User Details**_.  From the this page the user can update the current user, delete them, or go back to the _**Users**_ page.

![user_details](https://github.com/wa6c6/CS5551-Labs/blob/master/lab_10/Documentation/mock_user_details.png)

## Screen Shots
***

_**Login**_
![login](https://github.com/wa6c6/CS5551-Labs/blob/master/lab_10/Documentation/login.png)

_**Login Error**_
![login_error](https://github.com/wa6c6/CS5551-Labs/blob/master/lab_10/Documentation/login_error.png)

_**Registration:**_

![registration](https://github.com/wa6c6/CS5551-Labs/blob/master/lab_10/Documentation/registration.png)

_**Users:**_

![users](https://github.com/wa6c6/CS5551-Labs/blob/master/lab_10/Documentation/users.png)

_**User Details:**_

![user_details](https://github.com/wa6c6/CS5551-Labs/blob/master/lab_10/Documentation/user_details.png)

_**MongoDB**_
![mongodb](https://github.com/wa6c6/CS5551-Labs/blob/master/lab_10/Documentation/mongo-insert.png)