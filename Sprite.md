# このページは編集途中の物です。

## Description

***

## Variables
|名前|属性|初期値|概要|
|:--|:--|:--|:--|
|**texture**|_private Texture_|null||
|**gh**|_private int_|||
|**rect**|_private Size_|||

## Propertys
|名前|属性|get|set|
|:--|:--|:--|:--|
|**Rect**|_public Size_|rect||

## Functions
|名前|属性|概要|
|:--|:--|:--|
|**SetTexture(Texture _texture)**|_public void_|テクスチャを直接セットします。|
|**SetTexture(string filePath)**|_public void_|テクスチャをパスからセットします。|
|**GetTexture()**|_public Texture_|textureを返します。|
|**ClearTexture()**|_public void_|テクスチャを消します。|
|**Sprite(string filePath)**|_public_|テクスチャをパスからセットします。|
|**Sprite(Texture tex)**|_public_|テクスチャを直接セットします。|
|**Sprite()**|_public_||
|**Draw()**|_public sealed override void_|描画処理関数。|
|**Dispose(bool isFinalize)**|_protected override void_|終了処理関数。|
|**UpdateTexture()**|_protected virtual void_|Textureが変更された時の処理関数|