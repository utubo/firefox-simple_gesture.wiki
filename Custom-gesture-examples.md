[[jp]](./Custom-gesture-examples-[jp])
# Custom gesture examples

## Tab

### Input keyword and open google in a new tab
```javascript
/**
 * @name google
 */
const q = prompt();
if (q) {
    SimpleGesture.open('https://www.google.com/search?q=' + encodeURIComponent(q));
}
```

### Open target link in background
```javascript
/**
 * @name Open in bg
 */
let target = SimpleGesture.target;
while (target && !target.href) {
  target = target.parentNode;
}
if (target) {
  SimpleGesture.open(target.href, { active: false });
}
```

### Show URL and open target link in current tab.
```javascript
/**
 * @name Confirm URL
 */ 
for (let target = SimpleGesture.target; !!target; target = target.parentNode) {
  if (target.href) {
    if (confirm('Are you sure you want to open this URL?\n' + target.href)) {
      /* You can use "location.href" to open url in current tab. :) */
      location.href = target.href;
    }
    break;
  }
}
```

### Duplicate current tab. (Webextentions can't duplacted session.)
```javascript
/**
 * @name Duplicate current tab
 */ 
SimpleGesture.open(location.href);
```

## Common

### Paste and Go
```javascript
/**
 * @name Paste and Go
 */
navigator.clipboard.readText().then(text => {
  if (text.startsWith("http://") || text.startsWith("https://")) {
      SimpleGesture.open(text);
  } else {
      SimpleGesture.open('https://www.google.com/search?q=' + encodeURIComponent(text));
  }
});
```

### Focus to the first inputbox
``` javascript
/** @name Focus to the first inputbox */
for (let e of document.getElementsByTagName('INPUT')) {
  if (!e.getAttribute('type') || e.getAttribute('type').match(/text|search/)) {
    e.focus();
    e.select();
    break;
  }
}
```

## Media

### Cancel Fullscreen (only media player)
``` javascript
/** @name Cancel fullscreen */
document.mozFullScreenElement && document.mozCancelFullScreen();
```
Sorry, I couldn't find the way to go fullscreen.

### Rewind / Seek forward a video
Rewind 5sec.
```javascript
/** @name Rewind a video */
let video = SimpleGesture.target;
if (!video || video.tagName != 'VIDEO') {
  video = document.getElementsByTagName('VIDEO')[0];
}
if (video) {
  video.currentTime = video.currentTime - 5;
}
```
Seek forward 5sec.
```javascript
/** @name Seek forward a video */
let video = SimpleGesture.target;
if (!video || video.tagName != 'VIDEO') {
  video = document.getElementsByTagName('VIDEO')[0];
}
if (video) {
  video.currentTime = video.currentTime + 5;
}
```
You can insert this to first line for work on only Youtube.
``` javascript
if (!location.href.startsWith('https://m.youtube.com/')) { SimpleGesture.exit(); }
```
