[[jp]](./SimpleGesture.doCommand-[jp])
## (DRAFT in version2.7) SimpleGesture.doCommand

You can use `SimpleGesutre.doCommand()` to execute Simple-Gesutre's command.

### Syntax
```javascript
SimpleGesture.doCommand(commandName);
```

### Parameters
#### commandName
`reload`, `close`, etc...<br>
You can select with select box, if you enable "Experimental features" in Setting-page.

`toggleUserAgent` has a some options.
```javascript
// toggle 'ABC' <-> default
SimpleGesture.doCommand('toggleUserAgent', { userAgent: 'ABC' });
// change to 'ABC'.
SimpleGesture.doCommand('toggleUserAgent', { userAgent: 'ABC', force: true });
// reset.
SimpleGesture.doCommand('toggleUserAgent', { userAgent: null });
````

### Note
you can't change target of basic commands.  
```javascript
// when
// TAB-A = current tab
// TAB-B = next tab
SimpleGesture.doCommand('nextTab'); // Show TAB-B (this works. but...)
SimpleGesture.doCommand('reload'); // Reload TAB-A (NOT TAB-B !)
```
Because Simple-Gesture is simple.

### P.S.
I'm worried about name.<br>
`SimpleGesture.doCommand()`, `SimpleGesture.execute()`, `SimpleGesture.do()` or `SimpleGesture.exec()` etc...<br>
<br>
And, this API can be substituted by this code, so this API may not be necessary.
```javascript
browser.runtime.sendMessage(commandName);
```
or
```javascript
browser.runtime.sendMessage(JSON.stringify({ command: commandName, options...}));
```

