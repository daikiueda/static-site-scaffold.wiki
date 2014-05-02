# JavsScript

## 名前空間の定義

`assets/js/common/siteScript/$.namespace.js`は名前空間の定義を標準化します。

名前空間を要する機能を実装する場合に、以下のように記述できます。  
※$.namespace.jsの内容が先に実行されるようにファイルを構成する必要があります。

```JavaScript
$.namespace( "siteScript.utils" );

( function( siteScript ){
    "use strict";

    siteScript.utils.testFunction = function(){
        console.log( "this is test." );
    };

    $( function(){
        siteScript.utils.testFunction();
    } );
} )( $.namespace.getRoot() );
```

名前空間の内容をグローバルスコープに展開する必要がある場合は、
$.namespace.js（の処理を含むjsファイル）を読み込む&lt;script&gt;要素に、
`data-namespace`属性として任意の変数名を記述してください。

```HTML
<script src="common/js/common.js" data-namespace="sampleSite"></script>
```

## ソースコードの結合・圧縮
```Bash
$ grunt js
```
> https://www.npmjs.org/package/grunt-contrib-uglify

## テスト
Karma+PhantomJSによるヘッドレステストを実行します。
```Bash
$ grunt test
```
> https://www.npmjs.org/package/grunt-karma ( http://karma-runner.github.io/ )  
http://phantomjs.org/

* ### クロスブラウザ・テスト (experimental:skull:)
  ```Bash
  $ grunt test::browsers
  ```
  
* ### mocha + chai
  テストコードの記述には、mocha+chaiを用意しています。
  
  > http://visionmedia.github.io/mocha/ + http://chaijs.com/

* ### browserify
  テストコードの記述に、npmモジュールを使用（require）することができます。  
  ※npmモジュールを使用する場合は、jsファイルの名前の末尾を`.browserify.js`にしてください。
  > https://www.npmjs.org/package/grunt-browserify ( http://browserify.org/ )  

### カバレッジのレポート
ヘッドレステストの実行後、テスト結果と一緒にカバレッジのサマリーをレポートします。  
また、より詳細なカバレッジ・レポートが、`assets/js/tmp/__coverage/`に出力されます。
> https://github.com/karma-runner/karma-coverage

## JSDocの生成
ソースコードのコメントに記述されたJSDoc形式の情報をもとに、ドキュメントを生成します。

ドキュメントは、`assets/doc/js/`に出力されます。
```Bash
$ grunt jsdoc
```
> https://www.npmjs.org/package/grunt-jsdoc ( http://usejsdoc.org )
