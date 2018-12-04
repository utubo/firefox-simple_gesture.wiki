## (DRAFT in version 2.11)SimpleGesture.open

You can use `SimpleGesture.open(url)` to Open URL.

### Syntax
```javascript
SimpleGesture.open(url, options);
```
### Parameters
#### options
 * inNewTab ... boolean. Open url in a new tab. (default value is true.)
 * active ... boolean. Whether the tab should be active. (default value is true.)
 * code ... string. Javascript to inject, as a text string.

### Examples
```javascript
SimpleGesture.open('https://www.google.ne.jp');
```
```javascript
SimpleGesture.open(
    'https://www.google.ne.jp',
    {
        inNewTab: false,
        code: `alert('Hello');`
    }
);
```
