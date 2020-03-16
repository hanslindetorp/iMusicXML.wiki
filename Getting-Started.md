Learn how to install iMusic and implement four loops that can alternate by a javascript call.

### Prepare the audio loops
* Create a folder called ”audio” in your HTML-project.
* Put your audio loops (mp3) in the folder. 
  * There is an audio-folder in this directory including four loops, but if you rather make your own files then...
  * Bounce your tracks from your DAW into separate (mp3) files
  * Include audio tail to preserve reverb and sustained notes.


### Installation:
Make sure iMusic is included in your HTML-document. Download it from https://github.com/hanslindetorp/imusic
and specify a XML-file with your musical structure.

i.e.
```html
<script src="interactivemusic.min.js" data-music-structure="imusic.xml"></script>
```

### Configuration:
Open your XML-document and write the structure of your interactive music.

i.e.
```XML

```

### Implementation
Create one section for each loop. Note that you don't need to specify the folder ("audio") or the file extension (".mp3"). They are both default values.

```javascript
<?xml version="1.0" encoding="UTF-8"?>
<imusic version="1.0" tempo="60" timeSign="4/4" audioPath="audio" suffix="mp3" loopLength="4" >
	
	<arrangement select-group="section" select-value="A" src="A" selected="true" />
	<arrangement select-group="section" select-value="B" src="B" />		
	<arrangement select-group="section" select-value="C" src="C" />		
	<arrangement select-group="section" select-value="D" src="D" />		
	
</imusic>
```
The Arrangements belongs to the same "select-group" with different values. This is the base for iMusic to play one Arrangement at a time.
Each Arrangement will now contain one single track. They will all have 4 bars loops. See [Tracks](tracks.md) if you want to add more tracks.


Use Javascript for playing, stopping and selecting different Arrangements:

```javascript
iMusic.play();

iMusic.stop();

iMusic.select("section", "B");