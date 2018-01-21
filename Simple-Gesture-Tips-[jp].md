# カスタムジェスチャ

## Javascriptの例
### 選択中の文字列をgoogleで検索する
```javascript
/**
 * @name 選択中の文字列をググる
 */
const query = 'q=' + encodeURIComponent(getSelection().toString());
/* 最後に評価された式の結果に「url」というプロパティがある場合、
   新しいタブでそのURLを開きます。 */
const newTab = { url: ('https://www.google.com/search?' + query) };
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
## ページ送り
``` javascript
/** @name ページアップ */
window.scrollByPages(-1, { behavior: 'smooth' });
```
``` javascript
/** @name ページダウン */
window.scrollByPages(1, { behavior: 'smooth' });
```

## ビデオ再生時の全画面表示を解除する
``` javascript
/** @name 全画面表示を解除 */
document.mozFullScreenElement && document.mozCancelFullScreen();
```
ページ全体を全画面表示にする方法はないのかもしれない…
あと将来的に`mozFullScreenElement`とかは`moz`が取れて
`fullscreenElement`と`exitFullscreen`になります。(`s`は小文字になるらしい)

## その他の小技
### カスタムジェスチャでSimpleGestureの設定画面を開く
`URLを新しいタブ開く`を選択して、URLに`options.html`を指定してください。

### (実験中ver2.3)カスタムジェスチャのJavascriptを中断する
`SimpleGesture.exit()`でJavascriptを抜けることができます。  
`return`は、`return not in function.`エラーになります。
``` javascript
/** @name ぐぐる */
const q = prompt();
if (!q) SimpleGesture.exit(); 
const url = 'https://www.google.com/search?q=' + encodeURIComponent(getSelection().toString());
{ url: url };
```
