# このページは編集途中の物です。

## Description
このクラスは[Shape](https://github.com/folklorecrysisprogrammer/folklorecrisis/wiki/Shape)を継承しています。

***

## Propertys
|名前|属性|get|set|
|:--|:--|:--|:--|
|**Position**|_public Vect_|node.GlobalPos||

## Functions
|名前|属性|概要|
|:--|:--|:--|
|**Point(Node _node) : base(_node)**|_public_||
|**DebugDraw()**|_public override void_||
|**CheckHit(Point point)**|_public override bool_|falseが返ってきます。|
|**CheckHit(Shape shape)**|_public override bool_|shape.CheckHit(this)が返ってきます。|
|**CheckHit(Rect rect)**|_public override bool_|rect.CheckHit(this)が返ってきます。|