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

### ビデオ再生時の全画面表示を解除する
``` javascript
/** @name 全画面表示を解除 */
document.mozFullScreenElement && document.mozCancelFullScreen();
```
ページ全体を全画面表示にする方法はないのかもしれない…
あと将来的に`mozFullScreenElement`とかは`moz`が取れて
`fullscreenElement`と`exitFullscreen`になります。(`s`は小文字になるらしい)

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

## その他の小技
### タブを閉じる
`window.close();`の代わりに次のコードでタブを閉じることができます。
```javascript
browser.runtime.sendMessage('close');
```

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
### (DRAFT on ver.2.7) Simple-Gesutreのコマンドを実行する
`SimpleGesutre.doCommand()`でSimple-Gesutreのコマンドを実行できます。
```javascript
SimpleGesture.doCommand('reload');
```
'toggleUserAgent'には以下のオプションがあります。
```javascript
// UserAgentを'ABC' ⇔ デフォルトで切り替える
SimpleGesture.doCommand('toggleUserAgent', { userAgent: 'ABC' });
// UserAgentを'ABC'にする
SimpleGesture.doCommand('toggleUserAgent', { userAgent: 'ABC', force: true });
// UserAgentをデフォルトに戻す
SimpleGesture.doCommand('toggleUserAgent', { userAgent: null });
````
注意: スクリプトの中では「現在のタブ」は変更されません。
```javascript
// 以下のとき
// TAB-A = 表示中のタブ
// TAB-B = 次のタブ
SimpleGesture.doCommand('nextTab'); // 次のタブを表示する (これは動く)
SimpleGesture.doCommand('reload'); // 更新する (更新されるのはTAB-BではなくTAB-A)
```
対応しようとするとソースが大変なことになりそうなので許してください…
