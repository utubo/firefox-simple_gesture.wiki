## (DRAFT on ver.2.7) SimpleGesture.doCommand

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
