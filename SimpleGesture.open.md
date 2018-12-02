## (DRAFT in version 2.11)SimpleGesture.open

You can use `SimpleGesture.open(url)` to Open URL.

### Syntax
```javascript
SimpleGesture.open(url, options);
```
### Parameters
#### options
 * inNewTab ... Open url in a new tab. (default value is true.)
 * active ... Active the new tab. (default value is true.)
 * code ... Javascript to inject, as a text string.

### Examples
```javascript
SimpleGesture.open(
    'https://www.google.ne.jp',
    {
        inNewTab: false,
        code: `alert('Hello');`
    }
);
```
