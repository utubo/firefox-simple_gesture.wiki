You can send message to Simple gesture from your extension.

e.g.)
```javascript
chrome.runtime.sendMessage('simple_gesture@utb.dip.jp', 'disable').catch(e => console.log(e));
```

## Messages

### `disable`

Disable Simple Gesture on current tab.
(Same `toggle enable/disable` action)

### `enable`

Enable Simple Gesture on current tab.
(Same `toggle enable/disable` action)
