**Name:** Wayne Aulner

**Class ID:** 2

**Question:** Lab 9 requirements can be found [here](https://github.com/wa6c6/CS5551-Labs/blob/master/lab_9/Documentation/CS5551-Lab9.docx).

**Solution:**
I create a server that will call the ? Api and ? API .

For my server (per the requirements) I used [node.js](https://nodejs.org/en/), and [Express](https://www.npmjs.com/package/express). Additionally I used [Unirest](https://www.npmjs.com/package/unirest) and [Watson Developer Cloud Node.js SDK](https://www.npmjs.com/package/watson-developer-cloud#language-translator) to make the 2 REST calls that the requirements specified.

For my client I also used I used [node.js](https://nodejs.org/en/), and [Express](https://www.npmjs.com/package/express)

## Mockups
***
The first thing the user would see is the **Home** page:

![Home](https://github.com/wa6c6/CS5551-Labs/blob/master/lab_9/Documentation/mock-home.png)

To translate to Spanish the user just needs to enter the word or phrase and click **Translate to Spanish":

![translate](https://github.com/wa6c6/CS5551-Labs/blob/master/lab_9/Documentation/mock-translate.png)

If the user enters a "bad" word it will appear as a series of "*" in the output:

![translate-bad](https://github.com/wa6c6/CS5551-Labs/blob/master/lab_9/Documentation/mock-translate-bad-word.png)

## Screen Shots
***

![Home](https://github.com/wa6c6/CS5551-Labs/blob/master/lab_9/Documentation/home.png)

_**Translate:**_

![translate](https://github.com/wa6c6/CS5551-Labs/blob/master/lab_9/Documentation/translate.png)

_**Translate Bad Word:**_

![translate-bad](https://github.com/wa6c6/CS5551-Labs/blob/master/lab_9/Documentation/translate-bad-word.png)