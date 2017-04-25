## Description
物の形を表す基底クラスです。<br>
継承先にある[Rect](https://github.com/folklorecrysisprogrammer/folklorecrisis/wiki/Rect)、[Point](https://github.com/folklorecrysisprogrammer/folklorecrisis/wiki/Point)を前提とした関数も含まれています。

***

## Variables
|名前|属性|初期値|概要|
|:--|:--|:--|:--|
|**node**|_public Node_|||

## Functions
|名前|属性|概要|
|:--|:--|:--|
|**Shape(Node _node)**|_public_|nodeに引数を代入します。|
|**DebugDraw()**|_public abstract void_|デバッグ時の描画関数。<br>また、任意でオーバーライド出来ます。|
|**CheckHit(Shape shape)**|_public abstract bool_|シェイプとの衝突判定を返します。<br>また、任意でオーバーライド出来ます。|
|**CheckHit(Rect shape)**|_public abstract bool_|四角形との衝突判定を返します。<br>また、任意でオーバーライド出来ます。|
|**CheckHit(Point shape)**|_public abstract bool_|点との衝突判定を返します。<br>また、任意でオーバーライド出来ます。|