**Name:** Wayne Aulner

**Class ID:** 2

**Question:** Lab 4 requirements can be found [here](https://dl.dropboxusercontent.com/u/375355/CS5551-Fall2016/Tutorial4/CS5551-Lab4.pdf).

**Solution:**
For this lab I built an Android application that converts speech to text. The requirements for this lab didn't mandate that I had to hook into a 3rd party OAuth, such as Google or Facebook, so I just threw together a quick shell that assumed it would plug into some proprietary OAuth system at a future point. For the speech to text I used [Google RecognizerIntent API](https://developer.android.com/reference/android/speech/RecognizerIntent.html).

_**Login in with email="admin@whatever.com" and password="admin"**_

## Mockups
***
The first thing the user would see is the login page:

![Login](https://github.com/wa6c6/CS5551-Labs/blob/master/lab_4/Documentation/mockup-index.png)

Once they are logged in they would push the microphone and say what they wanted converted to text.

![Speech To Text](https://github.com/wa6c6/CS5551-Labs/blob/master/lab_4/Documentation/mockup-speech_to_text.png)

They would speak into their phone

![Say Something](https://github.com/wa6c6/CS5551-Labs/blob/master/lab_4/Documentation/mockup-say_something.png)

And the text would be displayed to the screen

![Text](https://github.com/wa6c6/CS5551-Labs/blob/master/lab_4/Documentation/mockup-text.png)


## Screen Shots
***
_**Login in with email="admin@whatever.com" and password="admin"**_

![Login](https://github.com/wa6c6/CS5551-Labs/blob/master/lab_4/Documentation/login.png)


_**Tap the mic and start speaking:**_

![Speech To Text](https://github.com/wa6c6/CS5551-Labs/blob/master/lab_4/Documentation/speech-to-text.png)


_**Speak:**_

![Say Something](https://github.com/wa6c6/CS5551-Labs/blob/master/lab_4/Documentation/say-something.png)


_**Resulting text:**_

![Text](https://github.com/wa6c6/CS5551-Labs/blob/master/lab_4/Documentation/text.png)
