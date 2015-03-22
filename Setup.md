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

* __[Node.js](http://nodejs.org/)__  
  ※Macユーザーの方には[nodebrew](https://github.com/hokaccha/nodebrew)がオススメです。
  * __grunt-cli__

    ```Shell
    $ (sudo) npm install grunt-cli -g
    ```
  * __bower__

    ```Shell
    $ (sudo) npm install bower -g
    ```

* __Ruby v2.x__ （[Windowsのみ](http://rubyinstaller.org/downloads/)）
  * __Compass__

    ```Shell
    $ (sudo) gem install compass
    ```

* __Java runtime__  
  [Java 8（またはJava 7）の実行環境](http://www.oracle.com/technetwork/java/javase/downloads/index.html)が必要です。

### Windowsの場合、さらに以下が必要です。

* __[Python v2.7.x](https://www.python.org/download/)__
* __[Microsoft Visual Studio Express 2013](http://go.microsoft.com/?linkid=9816758)__  
（または同等のC++コンパイル環境）

> https://github.com/TooTallNate/node-gyp#installation

## 環境構築

```Shell
$ git clone https://github.com/daikiueda/static-site-scaffold.git
$ cd static-site-scaffold/manager/
$ npm install
```
