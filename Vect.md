## Description
Vectの構造体。

***

## Variables
|名前|属性|初期値|概要|
|:--|:--|:--|:--|
|**x**|_public double_||X成分。|
|**y**|_public double_||Y成分|

## Functions
|名前|属性|概要|
|:--|:--|:--|
|**Vect(double _x,double _y)**|_public_|x、yのセット。<br>コンストラクタ。|
|**SetVect(double _x,double _y)**|_public void_|x、yのセット。|
|**Size()**|_public double_|ベクトルの大きさを返す。|
|**Dot(Vect v)**|_public double_|内積を返す。|
|**Cross(Vect v)**|_public double_|外積を返す。|
|**RotationTo(Vect cv, double angle)**|_public Vect_|cvを中心としてangle（度数法）分回転させた位置ベクトルを返す。|
|**RotationToX(Vect cv, double angle)**|_public double_|RotationTo関数のX成分のみを返す。|
|**RotationToY(Vect cv, double angle)**|_public double_|RotationTo関数のY成分のみを返す。|
|**MakeAngle(double angle)**|_static public Vect_|角度から単位ベクトルを生成して返す。|

## Operators
>**Vect同士の足し算**<br>
>new Vect(左辺+右辺)を返します。

>**Vect同士の引き算**<br>
>new Vect(左辺-右辺)を返します。

>**scaleとVectの掛け算**<br>
>new Vect(Vect.x * scale,Vect.y * scale)を返します。