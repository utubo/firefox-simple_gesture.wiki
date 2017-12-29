# Simple Gesture Tips

## Custom gesture script sample

### Search selected text in a new Tab
```
var query = 'q=' + encodeURIComponent(getSelection().toString);
var newTabUrl = 'https://www.google.com/search?' + query;
// If the last evaluated statement is URL then Simple-Gesture opens it in a new tab.
newTabUrl;
```

