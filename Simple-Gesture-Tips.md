# Custom gesture tips

## Javascript samples
### Search selected text in a new tab
```javascript
/**
 * @name Search selected text
 */
const query = 'q=' + encodeURIComponent(getSelection().toString());
/* If the last evaluated statement has 'url' property,
   then Simple-Gesture opens it in a new tab. */
const newTab = { url: ('https://www.google.com/search?' + query) };
newTab;
```

### Open target link in background
```javascript
/**
 * @name Open in bg
 */
/* You can use "SimpleGesture.target" to get the gesture target. */
let target = SimpleGesture.target;
while (target && !target.href) {
  target = target.parentNode;
}
/* If the last evaluated statement's 'active' property is false,
   then Simple-Gesture opens it in background. */
const newTab = target ? { url: target.href, active: false } : null;
newTab;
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

## PageUP/PageDown
``` javascript
/** @name pageUp */
window.scrollByPages(-1, { behavior: 'smooth' });
```
``` javascript
/** @name pageDown */
window.scrollByPages(1, { behavior: 'smooth' });
```

## Cancel Fullscreen (only media player)
``` javascript
/** @name Cancel fullscreen */
document.mozFullScreenElement && document.mozCancelFullScreen();
```
Sorry, I couldn't find the way to go fullscreen.

## Other tips
### Open Simple-Gesture's settings page with custom gesture
Select `Open URL in a new tab.` and set URL `options.html`.

### (DRAFT on ver.2.3) How to exit javascript
You can use `SimpleGesture.exit()` to exit javascript.
```javascript
/** @name google */
const q = prompt();
if (!q) SimpleGesture.exit(); 
const url = 'https://www.google.com/search?q=' + encodeURIComponent(getSelection().toString());
{ url: url };
```
