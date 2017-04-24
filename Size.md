# このページは編集途中の物です。

## Description
Sizeは構造体です。

***

## Variables
|名前|属性|初期値|概要|
|:--|:--|:--|:--|
|**size**|_private Vect_|||

## Propertys
|名前|属性|get|set|
|:--|:--|:--|:--|
|**Width**|_public double_|size.x|size.x = value|
|**Height**|_public double_|size.y|size.y = value|

## Functions
|名前|属性|概要|
|:--|:--|:--|
|**Size(double x,double y)**|_public_|sizeに引数のVectを代入します。|
|**Size(Vect _size)**|_public_|sizeに引数を代入します。|

## Operators
>**Size同士の足し算**<br>
>new Size(左辺+右辺)を返します。

>**Size同士の引き算**<br>
>new Size(左辺-右辺)を返します。

>**scaleとSizeの掛け算**<br>
>new Size(左辺*右辺)を返します。