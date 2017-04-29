## Description
このクラスは[Shape](https://github.com/folklorecrysisprogrammer/folklorecrisis/wiki/Shape)を継承しています。

***

## Propertys
|名前|属性|概要|
|:--|:--|:--|
|**Position**|_public [Vect](https://github.com/folklorecrysisprogrammer/folklorecrisis/wiki/Vect)_|node.GlobalPosの値を取得します。|

## Functions
|名前|属性|概要|
|:--|:--|:--|
|**Point([Node](https://github.com/folklorecrysisprogrammer/folklorecrisis/wiki/Node) _node) : base(_node)**|_public_|[Node](https://github.com/folklorecrysisprogrammer/folklorecrisis/wiki/Node)に[Point](https://github.com/folklorecrysisprogrammer/folklorecrisis/wiki/Point)を設定します。|
|**DebugDraw()**|_public sealed override void_|デバッグ時の描画関数。|
|**CheckHit([Point](https://github.com/folklorecrysisprogrammer/folklorecrisis/wiki/Point) point)**|_public sealed override bool_|falseが返ってきます。|
|**CheckHit([Shape](https://github.com/folklorecrysisprogrammer/folklorecrisis/wiki/Shape) shape)**|_public sealed override bool_|引数との衝突判定が返ってきます。|
|**CheckHit([Rect](https://github.com/folklorecrysisprogrammer/folklorecrisis/wiki/Rect) rect)**|_public sealed override bool_|引数との衝突判定が返ってきます。|