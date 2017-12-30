# カスタムジェスチャの例

## 選択したテキストをgoogleで検索する
```
const query = 'q=' + encodeURIComponent(getSelection().toString);
// 最後に評価された式の結果に「url」というプロパティがある場合、
// 新しいタブでそのURLを開きます。
const newTab = { url: ('https://www.google.com/search?' + query) };
newTab;
```

## リンクをバックグラウンドで開く
```
// 「SimpleGesture.target」でジェスチャの起点の要素を取得できます。
let target = SimpleGesture.target;
while (target && !target.href) {
  target = target.parentNode; // 親がAタグかもしれないので探す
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
