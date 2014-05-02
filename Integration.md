# Integration

## 全体ビルド
Sass/CompassのコンパイルやJavaScriptの圧縮などを、ひととおり実行します。
```Bash
$ grunt build
```

## ファイル監視とライブ・リロード
scssファイルやjsファイルを監視して、更新時に対応する処理を自動で実行します。  
また、同時にブラウザを自動でリロードして、表示を更新します。
```Bash
$ grunt server
```
終了は、```Ctrl + c```。
> https://www.npmjs.org/package/grunt-contrib-watch  
https://www.npmjs.org/package/grunt-contrib-connect

## タスク・メニュー
対話的なメニューから、実行したい処理（タスク）を選択できます。
```Bash
$ grunt
```
> https://www.npmjs.org/package/grunt-prompt
