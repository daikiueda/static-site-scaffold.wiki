# HTML

## DreamWeaverテンプレート

* `analytics.dwt`  
  Google Analyticsの計測タグなど、ページデザインに関わらない要素を一元管理します。

  * `base.dwt`  
    ヘッダーやフッター、グローバルナビゲーションなど、サイトデザインの共通要素を一元管理します。

    * `contents_page.dwt`  
      ナーカルナビゲーションなど、コンテンツページに共通する要素を一元管理します。

## 構文チェック

htdocs以下のすべてのhtmlファイルを対象に、構文チェックを実行します。

構文チェックは、HTML5対応のサービス「[validator.nu](http://validator.nu/)」と同等です。

```Bash
$ grunt htmllint
```
> https://www.npmjs.org/package/grunt-html ( https://validator.github.io/ )

## &lt;title&gt;, description, keyword, OGPの一括更新（オプション[*](#excel)）

サイトマップ（Excelファイル）の内容にあわせて、htmlファイル中の情報を更新します。

 * &lt;title&gt;
 * &lt;meta name="description" content=""&gt;
 * &lt;meta name="keywords" content=""&gt;
 * OGP
   * &lt;meta property="og:url" content=""&gt;
   * &lt;meta property="og:title" content=""&gt;
   * &lt;meta property="og:description" content=""&gt;
   * &lt;meta property="og:image" content=""&gt;
 * &lt;link rel="canonical" href=""&gt;

```Bash
$ grunt meta_excel

# special function!
# サイトマップに示されたパスにhtmlファイルが存在しない場合、ファイルを生成します。
$ grunt meta_excel::generate
```
> https://www.npmjs.org/package/grunt-meta-excel

## ナビゲーションの一括更新（オプション[*](#excel)）

サイトマップ（Excelファイル）の内容にあわせて、htmlファイル中のナビゲーションを更新します。

 * トピックパス（パン屑ナビゲーション）
 * ローカルナビゲーション

```Bash
$ grunt update_nav_excel
```

--------

## <a name="excel"></a>オプション：Excel連携機能
`grunt-meta-excel`モジュールをインストールします。
```Bash
$ npm install excel-meta-excel
```