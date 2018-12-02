## (DRAFT in version2.7)SimpleGesture.exit

You can use `SimpleGesture.exit()` to exit javascript.

### Syntax
```javascript
SimpleGesture.exit(); 
```

### Examples

```javascript
/** @name google */
const q = prompt();
if (!q) SimpleGesture.exit(); 
const url = 'https://www.google.com/search?q=' + encodeURIComponent(getSelection().toString());
{ url: url };
```

