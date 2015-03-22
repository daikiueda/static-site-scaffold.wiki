# Integration

## 全体ビルド
Sass/CompassのコンパイルやJavaScriptの圧縮などを、ひととおり実行します。
```Shell
$ grunt build
```

## ファイル監視とライブ・リロード
scssファイルやjsファイルを監視して、更新時に対応する処理を自動で実行します。  
また、同時にブラウザを自動でリロードして、表示を更新します。
```Shell
$ grunt server
```
終了は、```Ctrl + c```。
> https://www.npmjs.org/package/grunt-contrib-watch  
https://www.npmjs.org/package/grunt-contrib-connect

## スクリーンショットの一括出力
htdocs以下のすべてのhtmlファイルを対象に、スクリーンショットを取得しpngファイルとして出力します。
```Shell
$ grunt screen_shot
```
> https://www.npmjs.org/package/webshot

* ### レスポンシブWebデザイン対応
  オプションとしてウィンドウの横幅の数値を複数指定することで、
  任意の横幅ごとのスクリーンショットを同時に出力することができます。

  ```JavaScript
  grunt.initConfig( {
      // 該当箇所以外は省略
      dump_pages: {
          main: {
              options: {
                  widths: [ 640, 1024 ]
              }
          }
      }
  } );
  ```

## タスク・メニュー
対話的なメニューから、実行したい処理（タスク）を選択できます。
```Shell
$ grunt
```
> https://www.npmjs.org/package/grunt-prompt
