# セットアップ

## 前提条件

* __Git__ （[Windowsのみ](http://git-scm.com/downloads)）
  * Windows環境の場合、インストール時のオプションで、[コマンドラインからの実行を有効にする](http://bower.io/#a-note-for-windows-users)必要があります。
  * gitプロトコルでの通信に対応している必要があります。  
    ポートがふさがれている場合は、以下のようなgitの設定ファイル「```.gitconfig```」を  
    ユーザーホームディレクトリに設置することで、対応可能です。
    
    ```
    [url "https://"]
      insteadOf = git://
    ```

* __Ruby v2.x__ （[Windowsのみ](http://rubyinstaller.org/downloads/)）
  * __Compass__
      
    ```Bash
    $ (sudo) gem install compass
    ```

* __[node.js](http://nodejs.org/)__  
  ※Macユーザーの方には[nodebrew](https://github.com/hokaccha/nodebrew)がオススメです。
  * __grunt-cli__
    
    ```Bash
    $ (sudo) npm install grunt-cli -g
    ```
  * __bower__
    
    ```Bash
    $ (sudo) npm install bower -g
    ```

* __Java runtime__
  * OS X 10.10 Yosemiteには__[Java for OS X 2014-001](http://support.apple.com/kb/DL1572)__が適用できる。（Appleが提供しているJava6仕様のJVM）
 
### Windowsの場合、さらに以下が必要です。

* __[Python v2.7.x](https://www.python.org/download/)__
* __[Microsoft Visual Studio Express 2013](http://www.microsoft.com/ja-jp/download/details.aspx?id=40787)__ （または同等のコンパイル環境）

> https://github.com/TooTallNate/node-gyp#installation

## 環境構築

```Bash
$ git clone https://github.com/daikiueda/static-site-scaffold.git
$ cd static-site-scaffold/assets/
$ npm install
```