## (DRAFT in version 2.11)SimpleGesture.open

You can use `SimpleGesture.open(url)` to Open URL.

### Syntax
```javascript
SimpleGesture.open(url, options);
```
### Parameters
#### `url`
 string that starts with `http://` or `https://`.
#### `options` (Optional)
 * inNewTab ... boolean. Open url in a new tab.  (Optional, Default value is true.)
 * active ... boolean. Whether the tab should be active.  (Optional, Default value is true.)
 * discarded ... boolean. The tab's content is loaded when the tab is activated. (Optional, Default value is false.)
 * code ... string. Javascript to inject, as a text string. (Optional)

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
