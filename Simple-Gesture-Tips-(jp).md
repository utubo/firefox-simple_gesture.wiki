# カスタムジェスチャの例

## 選択したテキストをgoogleで検索する
```
const query = 'q=' + encodeURIComponent(getSelection().toString);
const newTab = { url: ('https://www.google.com/search?' + query) };
// 最後に評価された式の結果に「url」というプロパティがある場合、
// 新しいタブでそのURLを開きます。
newTab;
```

## リンクをバックグラウンドで開く
```
// You can use "SimpleGesture.target" to get the gesture target.
let target = SimpleGesture.target;
while (target && !target.href) {
  target = target.parentNode;
}
// URLの他に、「active: false」を指定すると、バックグラウンドで開きます。
const newTab = target && { url: target.href, active: false } || null;
newTab;
```

## URLを確認してから現在のタブで開く
```
for (let target = SimpleGesture.target; !!target; target = target.parentNode) {
  if (target.href) {
    if (confirm('このURLを開きますか?\n' + target.href)) {
      // 現在のタブで開くならコレでOK!
      location.href = target.href;
    }
    break;
  }
}
```

## Simple Gestureの設定画面を開く
「URLを新しいタブ開く」を選択して、URLに「options.html」を指定してください。
