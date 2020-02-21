# 設定あれこれ
## コマンド表示の背景色を半透明にする
コマンド表示の背景色は、`#RRGGBBAA`形式で半透明を指定できます。<br>
例
```
#11223399
```
というか普通にcssで指定できるものなら何でもOKのはず<br>
例
```
rgba(100, 100, 100, .5)
```

# カスタムジェスチャ

## Javascriptの例
### 入力した文字列をgoogleで検索する
```javascript
/**
 * @name ググる
 */
const q = prompt();
/* 最後に評価された式の結果に「url」というプロパティがある場合、
   新しいタブでそのURLを開きます。 */
const newTab = q ? { url: ('https://www.google.com/search?q=' + encodeURIComponent(q)) } : null;
newTab;
```

### リンクをバックグラウンドで開く
```javascript
/**
 * @name バックグラウンドで開く
 */
/* 「SimpleGesture.target」でジェスチャの起点の要素を取得できます。 */
let target = SimpleGesture.target;
while (target && !target.href) {
  target = target.parentNode; /* 親がAタグかもしれないので探す */
}
/* 「active: false」を指定すると、バックグラウンドで開きます。 */
const newTab = target ? { url: target.href, active: false } : null;
newTab;
```

### URLを確認してから現在のタブで開く
```javascript
/**
 * @name リンクのURLを確認
 */
for (let target = SimpleGesture.target; !!target; target = target.parentNode) {
  if (target.href) {
    if (confirm('このURLを開きますか?\n' + target.href)) {
      /* 現在のタブで開くならコレでOK! */
      location.href = target.href;
    }
    break;
  }
}

```

### 貼り付けて移動
```javascript
/**
 * @name Paste and Go
 */
navigator.clipboard.readText().then(text => {
  if (text.startsWith("http://") || text.startsWith("https://")) {
      SimpleGesture.open(text);
  } else {
      SimpleGesture.open('https://www.google.com/search?q=' + encodeURIComponent(text));
  }
});
```

### 最初の入力欄にフォーカスする
``` javascript
/** @name 最初の入力欄にフォーカスする */
for (let e of document.getElementsByTagName('INPUT')) {
  if (!e.getAttribute('type') || e.getAttribute('type').match(/text|search/)) {
    e.focus();
    e.select();
    break;
  }
}
```

### ビデオ再生時の全画面表示を解除する
``` javascript
/** @name 全画面表示を解除 */
document.mozFullScreenElement && document.mozCancelFullScreen();
```
ページ全体を全画面表示にする方法はないのかもしれない…
あと将来的に`mozFullScreenElement`とかは`moz`が取れて
`fullscreenElement`と`exitFullscreen`になります。(`s`は小文字になるらしい)

### ビデオを5秒戻す/進める
5秒戻す
```javascript
/** @name ビデオを5秒戻す */
let video = SimpleGesture.target;
if (!video || video.tagName != 'VIDEO') {
  video = document.getElementsByTagName('VIDEO')[0];
}
if (video) {
  video.currentTime = video.currentTime - 5;
}
```
5秒進める
```javascript
/** @name ビデオを5秒進める */
let video = SimpleGesture.target;
if (!video || video.tagName != 'VIDEO') {
  video = document.getElementsByTagName('VIDEO')[0];
}
if (video) {
  video.currentTime = video.currentTime + 5;
}
```
Youtubeだけで動かしたいときは↓を最初の行に入れてください。
``` javascript
if (!location.href.startsWith('https://m.youtube.com/')) { SimpleGesture.exit(); }
```

## API
SimpleGestureが用意したAPIを利用して、いくつか特殊な操作を行えます。<br>
[HOME](./)

## その他の小技
### タブを閉じる
`window.close();`の代わりに次のコードでタブを閉じることができます。
```javascript
browser.runtime.sendMessage('close');
```
