# HTML

## DreamWeaverテンプレート

* `analytics.dwt`  
  Google Analyticsの計測タグなど、ページデザインに関わらない要素を一元管理します。

  * `base.dwt`  
    ヘッダーやフッター、グローバルナビゲーションなど、サイトデザインの共通要素を一元管理します。

    * `contents_page.dwt`  
      ナーカルナビゲーションなど、コンテンツページに共通する要素を一元管理します。

## 構文チェック

HTML5対応の構文チェックサービス「[validator.nu](http://validator.nu/)」と同等のチェックを、
htdocs以下のすべてのhtmlファイルを対象に実行します。

```Bash
$ grunt htmllint
```
> https://www.npmjs.org/package/grunt-html ( https://validator.github.io/ )

## &lt;title&gt;, description, keyword, OGPの一括更新（オプション）

サイトマップ（Excelファイル）の内容にあわせて、htmlファイル中の情報を更新します。

```Bash
$ grunt meta_excel

# special function!
# サイトマップに示されたパスにhtmlファイルが存在しない場合、ファイルを生成します。
$ grunt meta_excel::generate
```
> https://www.npmjs.org/package/grunt-meta-excel
