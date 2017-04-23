# このページは編集途中の物です。

## Description
このクラスは[Component](https://github.com/folklorecrysisprogrammer/folklorecrisis/wiki/Component)と[Sprite](https://github.com/folklorecrysisprogrammer/folklorecrisis/wiki/Sprite)を継承しています。

***

## Variables
|名前|属性|初期値|概要|
|:--|:--|:--|:--|
|**textures**|_List<[Texture](https://github.com/folklorecrysisprogrammer/folklorecrisis/wiki/Texture)>_|new List<[Texture](https://github.com/folklorecrysisprogrammer/folklorecrisis/wiki/Texture)>()|画像のリストです。|
|**index**|_private int_|0|リストの読み込み位置。|
|**speed**|_private uint_|0|コマ送りの速さ（フレーム単位）|

## Propertys
|名前|属性|get|set|
|:--|:--|:--|:--|
|**Speed**|_public uint_|speed|speed = value|

## Functions
|名前|属性|概要|
|:--|:--|:--|
|**Update()**|_public override IEnumerator_|アニメーションする。|
|**AddTexture(string path)**|_public void_|アニメーション画像を追加。|
|**AddTexture(Texture texture)**|_public void_|アニメーション画像を追加。|