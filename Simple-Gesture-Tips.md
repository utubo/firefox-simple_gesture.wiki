# Sample custom-gestures

## Search selected text in a new tab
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

## Open target link in background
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

## Show URL and open target link in current tab.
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

## (DRAFT on ver.2.3) Input word and open google. 
u can use `SimpleGesture.exit()` instead of `return`. on ver.2.3a1
```javascript
/** @name google */
const q = prompt('Search with Google');
/* (DRAFT) u can use SimpleGesture.exit() for exit javascript. */
if (!q) SimpleGesture.exit(); 
const url = 'https://www.google.com/search?q=' + encodeURIComponent(getSelection().toString());
{ url: url };
```

## Open Simple-Gesture's settings page
Select "Open URL in a new tab."
and set URL "options.html".

