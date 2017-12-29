# Simple Gesture Tips

## Custom gesture sample

### Open Simple-Gesture's settings page.
Select `Open URL in a new tab.`
and set URL `options.html`.

### Search selected text in a new Tab
```
var query = 'q=' + encodeURIComponent(getSelection().toString);
var newTabUrl = 'https://www.google.com/search?' + query;
// If the last evaluated statement is URL then Simple-Gesture opens it in a new tab.
newTabUrl;
```

