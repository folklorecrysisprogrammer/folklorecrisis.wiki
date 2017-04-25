## Description
Sizeは構造体です。

***

## Variables
|名前|属性|初期値|概要|
|:--|:--|:--|:--|
|**size**|_private [Vect](https://github.com/folklorecrysisprogrammer/folklorecrisis/wiki/Vect)_||サイズ保存用の構造体。|

## Propertys
|名前|属性|概要|
|:--|:--|:--|
|**Width**|_public double_|size.xの値を取得、代入します。|
|**Height**|_public double_|size.yの値を取得、代入します。|

## Functions
|名前|属性|概要|
|:--|:--|:--|
|**Size(double x,double y)**|_public_|sizeに引数のVectを代入します。|
|**Size([Vect](https://github.com/folklorecrysisprogrammer/folklorecrisis/wiki/Vect) _size)**|_public_|sizeに引数を代入します。|

## Operators
>**Size同士の足し算**<br>
>new Size(左辺+右辺)を返します。

>**Size同士の引き算**<br>
>new Size(左辺-右辺)を返します。

>**scaleとSizeの掛け算**<br>
>new Size(左辺*右辺)を返します。