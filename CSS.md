# CSS

## Sass/Compass（*.scss）のコンパイル
```Bash
$ grunt css

# webfontの生成を省略する場合
$ grunt compass
```
> http://sass-lang.com/ + http://compass-style.org/  
https://www.npmjs.org/package/grunt-contrib-compass

## アイコン用Webfontの生成 :sweat_drops:
SVG形式のベクター画像をwebfont形式（woff,ttf,svg,eot）に変換します。  
また、それらをCSSで活用するためのCompassのmixinを定義します。

`assets/font-svg/`以下のディレクトリをひとつのfont-faceとします。

```Bash
$ grunt webfont
```
> https://www.npmjs.org/package/grunt-webfont

### :sweat_drops: この機能は使用実績が十分ではありません。:sweat_drops:
OSX 10.9.2 + FontForge 環境で動作を確認していますが、その他の環境での動作は未検証です。  
また、生成されたフォントの見ばえなど、実践的な調整が必要です。

## スタイルガイドの生成
css（scss）コードのコメントに記述されたMarkdown形式の情報をもとに、ドキュメントを生成します。

ドキュメントは、assets/doc/css/に出力されます。
```Bash
$ grunt cssdoc
```
> https://www.npmjs.org/package/grunt-styleguide