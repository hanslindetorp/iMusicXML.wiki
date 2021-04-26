In this getting-started-tutorial you learn how to implement two audio loops into an HTML-project using iMusic. You also learn how to trigger  them using the built-in timing features without a single line of javascript. Finally you learn how to make custom javascript calls and where you can find more information.

There is a completed version of the project available at https://hanslindetorp.github.io/imusic/demos/getting-started


### Add iMusic to your project
* Download the latest imusic_xxx.js file from https://github.com/hanslindetorp/imusic and put it into your HTML root
* Create an empty XML-file and name it "imusic.xml" in the same folder
* Edit your index.html-file and add a script-tag referring to the iMusic-files

i.e.
```html
<script src="imusic_xx.js" data-music-structure="imusic.xml"></script>
```

(replace "xxx" with the current version number)


### Prepare the audio loops
* Create two mp3-loops with the same tempo and time signature and the names "A.mp3" and "B.mp3"
* Put your audio loops (mp3) in a folder called "audio" in your HTML-root


### Musical structure:
* Edit the imusic.xml-file and add the following code
* Change the tempo, time signature and loopLength to match your audio loops

```XML
<?xml version="1.0" encoding="UTF-8"?>
<imusic version="1.0" tempo="60" timeSign="4/4" loopLength="4" showGUI="false">
  <arrangement id="A" src="audio/A.mp3"></arrangement>
  <arrangement id="B" src="audio/B.mp3"></arrangement>			
</imusic>
```

### HTML connection
* Create two buttons in the index.html-file using the following code

```HTML
<button data-imusic-play="A">Loop A</button>
<button data-imusic-play="B">Loop B</button>
<button data-imusic="stop">STOP</button>
```
The value of the attribute "data-imusic-play" refers to the id set for the different arrangements in imusic.xml.

### Test your project
iMusic uses XMLHttpRequest to buffer audio data and requires a test-server to work locally. One easy solution is to use "[Web Server For Chrome](https://chrome.google.com/webstore/detail/web-server-for-chrome/ofhbbkphhbklhfoeikjpcbhemlocgigb)"
* Make sure your test server points to your HTML root folder
* Open up the web page in a browser (on the URL http://127.0.0.1:8887/ or similar)
* Click the buttons to play one loop or the other. Please note that iMusic waits until the next barline and then makes a very short crossfade to the other file.


### Learn more
iMusic is a complex system with many possibilities to create a musical structure that suits your needs.

Read more about...
* ...playing several loops at the same time using [[Tracks]]
* ...triggering [[Sound Effects|Motifs]] and [[Motifs]] in sync with the loops
* ...creating random [[Variations]]
* ...accessing iMusic through the [[Javascript-API]]