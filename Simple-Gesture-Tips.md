# Custom gesture tips

## Javascript samples
### Input keyword and open google in a new tab
```javascript
/**
 * @name google
 */
const q = prompt();
/* If the last evaluated statement has 'url' property,
   then Simple-Gesture opens it in a new tab. */
const newTab = q ? { url: ('https://www.google.com/search?q=' + encodeURIComponent(q)) } : null;
newTab;
```

#### In next version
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

### Cancel Fullscreen (only media player)
``` javascript
/** @name Cancel fullscreen */
document.mozFullScreenElement && document.mozCancelFullScreen();
```
Sorry, I couldn't find the way to go fullscreen.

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

## Other tips
### Close current tab with user script.
You can use this code instead of `window.close();`
```javascript
browser.runtime.sendMessage('close');
```

### (DRAFT on ver.2.3) How to exit javascript
You can use `SimpleGesture.exit()` to exit javascript.
```javascript
/** @name google */
const q = prompt();
if (!q) SimpleGesture.exit(); 
const url = 'https://www.google.com/search?q=' + encodeURIComponent(getSelection().toString());
{ url: url };
```

### (DRAFT on ver.2.7) How to execute Simple-Gesutre's command
You can use `SimpleGesutre.doCommand()` to execute Simple-Gesutre's command.
```javascript
SimpleGesture.doCommand('reload');
```

'toggleUserAgent' has a some options.
```javascript
// toggle 'ABC' <-> default
SimpleGesture.doCommand('toggleUserAgent', { userAgent: 'ABC' });
// change to 'ABC'.
SimpleGesture.doCommand('toggleUserAgent', { userAgent: 'ABC', force: true });
// reset.
SimpleGesture.doCommand('toggleUserAgent', { userAgent: null });
````

Note: you can't change target of basic commands.  
```javascript
// when
// TAB-A = current tab
// TAB-B = next tab
SimpleGesture.doCommand('nextTab'); // Show TAB-B (this works. but...)
SimpleGesture.doCommand('reload'); // Reload TAB-A (NOT TAB-B !)
```
Because Simple-Gesture is simple.
