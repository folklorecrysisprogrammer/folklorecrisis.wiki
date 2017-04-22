# このページは編集途中の物です。

## Description
Vectクラス。

***

## Variables
|名前|属性|初期値|概要|
|:--|:--|:--|:--|
|**x**|_public double_||x座標？|
|**y**|_public double_||y座標？|
|**speed**|_private uint_|0|コマ送りの速さ（フレーム単位）|

## Functions
|名前|属性|概要|
|:--|:--|:--|
|**Vect(double _x,double _y)**|_public_|x = _x;y = _y|
|**SetVect(double _x,double _y)**|_public void_|x = _x;y = _y|
|**+(Vect left,Vect right)**|_public static Vect operator_|new Vect(left.x + right.x,left.y + right.y)|
|***(double scale,Vect v)**|_public static Vect operator_|new Vect(v.x * scale,v.y * scale)|
|***(Vect v,double scale)**|_public static Vect operator_|new Vect(v.x * scale,v.y * scale)|
|**-(Vect left,Vect right)**|_public static Vect operator_|new Vect(left.x - right.x,left.y - right.y)|
|**Size()**|_public double_|Math.Sqrt(x * x + y * y)|
|**Dot(Vect v)**|_public double_|x * v.x + y * v.y|
|**Cross(Vect v)**|_public double_|x * v.y -v.x *y|
|**RotationTo(Vect cv, double angle)**|_public Vect_|return vv|
|**RotationToX(Vect cv, double angle)**|_public double_|return _x|
|**RotationToY(Vect cv, double angle)**|_public double_|return _y|
|**MakeAngle(double angle)**|_static public Vect_|return new Vect(Math.Cos(Utility.DegToRad(angle)), Math.Sin(Utility.DegToRad(angle)))|