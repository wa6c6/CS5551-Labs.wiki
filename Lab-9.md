**Name:** Wayne Aulner

**Class ID:** 2

**Question:** Lab 9 requirements can be found [here](https://github.com/wa6c6/CS5551-Labs/blob/master/lab_9/Documentation/CS5551-Lab9.docx).

**Solution:**
I created a **client** that simply prompts a user for a word or phrase, and provides a button for the user to translate the word or phrase into **Spanish**. The translated word or phrase is then displayed to the user.  If the user entered any "bad" word(s) those will be displayed as a series of "\*'.

Client
* Per the requirements, I used [Node.js](https://nodejs.org/en/), and [Express](https://www.npmjs.com/package/express).
* I used [Node REST Client](https://www.npmjs.com/package/node-rest-client) to make the REST call to my Private REST Server.

The **"private" server** I created accepts a JSON request ([see example] (https://github.com/wa6c6/CS5551-Labs/blob/master/lab_9/Documentation/server-request.json)) containing an **English** word or phrase. It makes REST calls to two public REST services. The first call is to Nutrino's [Bad Word Filter](https://market.mashape.com/neutrinoapi/bad-word-filter) REST service to see if the word or phrase contains any "bad" words.  If any are found they are converted to a string of "\*" characters.  The second call, takes the resulting "clean" word or phrase and calls a REST instance of [IBM's Watson Development Cloud - Language Translator] (http://www.ibm.com/watson/developercloud/language-translator.html), which translates the English word or phrase into **Spanish**.  The server replies to the client with a JSON reply ([see example] (https://github.com/wa6c6/CS5551-Labs/blob/master/lab_9/Documentation/server-reply.json)).

Private REST Server
* Per the requirements, I used [Node.js](https://nodejs.org/en/), and [Express](https://www.npmjs.com/package/express).
* I used [Unirest](https://www.npmjs.com/package/unirest) and [Watson Developer Cloud Node.js SDK](https://www.npmjs.com/package/watson-developer-cloud#language-translator) to make my 2 REST calls.

**NOTE:** Nutrino's Bad Word Filter REST Service only allows 25 hits per day for free, and IBMs Watson Language Translator only 250,000 characters.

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