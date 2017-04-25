## Description
このクラスは[Node](https://github.com/folklorecrysisprogrammer/folklorecrisis/wiki/Node)を継承しています。

***

## Variables
|名前|属性|初期値|概要|
|:--|:--|:--|:--|
|**control**|_public Control_|null||
|**windowX**|_private int_||画面の横幅。|
|**windowY**|_private int_||画面の縦幅。|

## Propertys
|名前|属性|概要|
|:--|:--|:--|
|**GetControl**|_public Control_|controlの値を取得。|
|**WindowX**|_public int_|WindowのWidthの値を取得。|
|**WindowY**|_public int_|WindowのHeightの値を取得。|

## Functions
|名前|属性|概要|
|:--|:--|:--|
|**Scene**|_public_|初期化します。|
|**Scene(Control control)**|_public_|描画先のControlを指定して初期化します。<br>（フォームと連携する場合は必ずこちらを使用する）|
|**Draw()**|_public sealed override void_|描画処理関数。|