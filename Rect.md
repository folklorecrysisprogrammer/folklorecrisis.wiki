# このページは編集途中の物です。

## Description
このクラスは[Shape](https://github.com/folklorecrysisprogrammer/folklorecrisis/wiki/Shape)を継承しています。

***

## Variables
|名前|属性|初期値|概要|
|:--|:--|:--|:--|
|**size**|_public Size_||四角形の縦と横幅。|
|**tsize**|_private Size_||縦と横幅の一時保存用。|
|**corner**|_private Vect[]_|new Vect[4]|四角形の四隅の座標。|

## Functions
|名前|属性|概要|
|:--|:--|:--|
|**Rect(Node _node,Size _size) : base(_node)**|_public_|size = _size;|
|**DebugDraw()**|_public override void_||
|**SetCorner()**|_private void_|cornerを計算で求める。|
|**CheckHit(Rect rect)**|_public override bool_|falseが返します。|
|**CheckHit(Shape shape)**|_public override bool_|shape.CheckHit(this)を返します。|
|**CheckHit(Point point)**|_public override bool_||