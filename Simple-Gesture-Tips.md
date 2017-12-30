# Sample custom-gestures

## Search selected text in a new tab
```
var query = 'q=' + encodeURIComponent(getSelection().toString);
var newTabUrl = 'https://www.google.com/search?' + query;
// If the last evaluated statement is URL then Simple-Gesture opens it in a new tab.
newTabUrl;
```

Next version may change last evaluted statement to this.
```
{ url: newTabUrl; }
```

## Open link in a new tab
```
// You can use "SimpleGesture.target" to get the gesture target.
let target = SimpleGesture.target;
while (target && !target.href) {
  target = target.parentNode;
}
const newTabUrl = target && target.href || null;
newTabUrl;
```

## Open Simple-Gesture's settings page
Select `Open URL in a new tab.`
and set URL `options.html`.

