## Description
このクラスは[Shape](https://github.com/folklorecrysisprogrammer/folklorecrisis/wiki/Shape)を継承しています。

***

## Variables
|名前|属性|初期値|概要|
|:--|:--|:--|:--|
|**size**|_public [Size](https://github.com/folklorecrysisprogrammer/folklorecrisis/wiki/Size)_||四角形の縦と横幅。|
|**tsize**|_private [Size](https://github.com/folklorecrysisprogrammer/folklorecrisis/wiki/Size)_||縦と横幅の一時保存用。|
|**corner**|_private [Vect](https://github.com/folklorecrysisprogrammer/folklorecrisis/wiki/Vect)[]_|new [Vect](https://github.com/folklorecrysisprogrammer/folklorecrisis/wiki/Vect)[4]|四角形の四隅の座標。|

## Functions
|名前|属性|概要|
|:--|:--|:--|
|**Rect([Node](https://github.com/folklorecrysisprogrammer/folklorecrisis/wiki/Node) _node,[Size](https://github.com/folklorecrysisprogrammer/folklorecrisis/wiki/Size) _size) : base(_node)**|_public_|[Node](https://github.com/folklorecrysisprogrammer/folklorecrisis/wiki/Node)に[Rect](https://github.com/folklorecrysisprogrammer/folklorecrisis/wiki/Rect)を設定します。|
|**DebugDraw()**|_public sealed override void_|デバッグ時の描画関数。|
|**SetCorner()**|_private void_|cornerを計算で求める。|
|**CheckHit([Rect](https://github.com/folklorecrysisprogrammer/folklorecrisis/wiki/Rect) rect)**|_public sealed override bool_|falseが返します。|
|**CheckHit([Shape](https://github.com/folklorecrysisprogrammer/folklorecrisis/wiki/Shape) shape)**|_public sealed override bool_|引数との衝突判定を返します。|
|**CheckHit([Point](https://github.com/folklorecrysisprogrammer/folklorecrisis/wiki/Point) point)**|_public sealed override bool_|引数との衝突判定を返します。|