# このページは編集途中の物です。

## Description
Vectの構造体。

***

## Variables
|名前|属性|初期値|概要|
|:--|:--|:--|:--|
|**x**|_public double_|||
|**y**|_public double_|||

## Functions
|名前|属性|概要|
|:--|:--|:--|
|**Vect(double _x,double _y)**|_public_|x = _x;y = _y|
|**SetVect(double _x,double _y)**|_public void_|x = _x;y = _y|
|**Size()**|_public double_|Math.Sqrt(x * x + y * y)|
|**Dot(Vect v)**|_public double_|x * v.x + y * v.y|
|**Cross(Vect v)**|_public double_|x * v.y -v.x *y|
|**RotationTo(Vect cv, double angle)**|_public Vect_|return vv|
|**RotationToX(Vect cv, double angle)**|_public double_|return _x|
|**RotationToY(Vect cv, double angle)**|_public double_|return _y|
|**MakeAngle(double angle)**|_static public Vect_|return new Vect(Math.Cos(Utility.DegToRad(angle)), Math.Sin(Utility.DegToRad(angle)))|

## Operators
|***(double scale,Vect v)**|_public static Vect operator_|new Vect(v.x * scale,v.y * scale)|
|***(Vect v,double scale)**|_public static Vect operator_|new Vect(v.x * scale,v.y * scale)|

>**Vect同士の足し算**<br>
>new Vect(左辺+右辺)を返します。

>**Vect同士の引き算**<br>
>new Vect(左辺-右辺)を返します。

>**scaleとVectの掛け算**<br>
>new Vect(Vect.x * scale,Vect.y * scale)を返します。