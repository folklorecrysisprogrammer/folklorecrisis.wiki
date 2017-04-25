## Description
このクラスは[IDisposable](https://msdn.microsoft.com/ja-jp/library/system.idisposable(v=vs.110).aspx)を継承します。

***

## Variables
|名前|属性|初期値|概要|
|:--|:--|:--|:--|
|**textureCore**|_private [TextureCore](https://github.com/folklorecrysisprogrammer/folklorecrisis/wiki/TextureCore)_|null|[TextureCore](https://github.com/folklorecrysisprogrammer/folklorecrisis/wiki/TextureCore)を保存します。|

## Propertys
|名前|属性|概要|
|:--|:--|:--|
|**Gh**|_public int_|グラフィックハンドルを返します。|

## Functions
|名前|属性|概要|
|:--|:--|:--|
|**Texture([TextureCore](https://github.com/folklorecrysisprogrammer/folklorecrisis/wiki/TextureCore) _textureCore)**|_public_|[TextureCore](https://github.com/folklorecrysisprogrammer/folklorecrisis/wiki/TextureCore)の参照数を増やします。|
|**Clone()**|_public [Texture](https://github.com/folklorecrysisprogrammer/folklorecrisis/wiki/Texture)_|複製します。|
|**Dispose()**|_public void_|[TextureCore](https://github.com/folklorecrysisprogrammer/folklorecrisis/wiki/TextureCore)の参照数を1減らします。|
|**Dispose(bool isFinalize)**|_private void_|実際の終了処理の実行。|
|**~Texture()**|||