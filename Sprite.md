## Description
このクラスは[Colision](https://github.com/folklorecrysisprogrammer/folklorecrisis/wiki/Colision)を継承しています。

***

## Variables
|名前|属性|初期値|概要|
|:--|:--|:--|:--|
|**texture**|_private [Texture](https://github.com/folklorecrysisprogrammer/folklorecrisis/wiki/Texture)_|null|テクスチャークラス参照。|
|**gh**|_private int_||グラフィックハンドルを格納します。（要らない子らしい）|
|**rect**|_private [Size](https://github.com/folklorecrysisprogrammer/folklorecrisis/wiki/Size)_||テクスチャーの縦幅と横幅。|

## Propertys
|名前|属性|概要|
|:--|:--|:--|
|**Rect**|_public [Size](https://github.com/folklorecrysisprogrammer/folklorecrisis/wiki/Size)_|rectの値を取得します。|

## Functions
|名前|属性|概要|
|:--|:--|:--|
|**SetTexture([Texture](https://github.com/folklorecrysisprogrammer/folklorecrisis/wiki/Texture) _texture)**|_public void_|テクスチャを直接セットします。|
|**SetTexture(string filePath)**|_public void_|テクスチャをパスからセットします。|
|**GetTexture()**|_public [Texture](https://github.com/folklorecrysisprogrammer/folklorecrisis/wiki/Texture)_|textureを返します。|
|**ClearTexture()**|_public void_|テクスチャを消します。|
|**Sprite(string filePath)**|_public_|テクスチャをパスからセットします。|
|**Sprite([Texture](https://github.com/folklorecrysisprogrammer/folklorecrisis/wiki/Texture) tex)**|_public_|テクスチャを直接セットします。|
|**Sprite()**|_public_||
|**Draw()**|_public sealed override void_|描画処理関数。|
|**Dispose(bool isFinalize)**|_protected override void_|終了処理関数。|
|**UpdateTexture()**|_protected virtual void_|Textureが変更された時の処理関数|