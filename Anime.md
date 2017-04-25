## Description
このクラスは[Component](https://github.com/folklorecrysisprogrammer/folklorecrisis/wiki/Component)を継承しています。<br>
また、このクラスは[Sprite](https://github.com/folklorecrysisprogrammer/folklorecrisis/wiki/Sprite)以外のクラスにはコンポーネントとして取り付けられません。

***

## Variables
|名前|属性|初期値|概要|
|:--|:--|:--|:--|
|**textures**|_List<[Texture](https://github.com/folklorecrysisprogrammer/folklorecrisis/wiki/Texture)>_|new List<[Texture](https://github.com/folklorecrysisprogrammer/folklorecrisis/wiki/Texture)>()|画像のリストです。|
|**index**|_private int_|0|リストの読み込み位置。|
|**speed**|_private uint_|0|コマ送りの速さ（フレーム単位）|

## Propertys
|名前|属性|概要|
|:--|:--|:--|
|**Speed**|_public uint_|speedの値を取得、代入します。|

## Functions
|名前|属性|概要|
|:--|:--|:--|
|**Update()**|_public override IEnumerator_|アニメーションを実行します。|
|**AddTexture(string path)**|_public void_|アニメーション画像をpathから追加します。|
|**AddTexture([Texture](https://github.com/folklorecrysisprogrammer/folklorecrisis/wiki/Texture) texture)**|_public void_|アニメーション画像をtextureから追加します。|