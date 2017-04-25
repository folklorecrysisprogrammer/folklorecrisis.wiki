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
|**Rect(Node _node,Size _size) : base(_node)**|_public_|Nodeに四角形を設定します。|
|**DebugDraw()**|_public override void_|デバッグ時の描画関数。|
|**SetCorner()**|_private void_|cornerを計算で求める。|
|**CheckHit(Rect rect)**|_public override bool_|falseが返します。|
|**CheckHit(Shape shape)**|_public override bool_|シェイプとの衝突判定を返します。|
|**CheckHit(Point point)**|_public override bool_|点との衝突判定を返します。|