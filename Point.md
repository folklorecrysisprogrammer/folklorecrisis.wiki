## Description
このクラスは[Shape](https://github.com/folklorecrysisprogrammer/folklorecrisis/wiki/Shape)を継承しています。

***

## Propertys
|名前|属性|概要|
|:--|:--|:--|
|**Position**|_public Vect_|node.GlobalPosの値を取得します。|

## Functions
|名前|属性|概要|
|:--|:--|:--|
|**Point(Node _node) : base(_node)**|_public_|NodeにPointを設定します。|
|**DebugDraw()**|_public override void_|デバッグ時の描画関数。|
|**CheckHit(Point point)**|_public override bool_|falseが返ってきます。|
|**CheckHit(Shape shape)**|_public override bool_|引数との衝突判定が返ってきます。|
|**CheckHit(Rect rect)**|_public override bool_|引数との衝突判定が返ってきます。|