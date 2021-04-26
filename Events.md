iMusic can be connected to user events using HTML-data-attributes. This makes it possible to control iMusic playback without writing a single line of javascript.


```HTML
<!doctype html>
<html>
  <head></head>
  <body>
    <button data-imusic-play="A">Loop A</button>
    <button data-imusic-play="B">Loop B</button>
    <button data-imusic="stop">STOP</button>
  </body>
</html>
```