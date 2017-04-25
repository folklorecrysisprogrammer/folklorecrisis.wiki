# このページは編集途中の物です。

## Description
このクラスは[IDisposable](https://msdn.microsoft.com/ja-jp/library/system.idisposable(v=vs.110).aspx)を継承します。

***

## Variables
|名前|属性|初期値|概要|
|:--|:--|:--|:--|
|**textureCore**|_private TextureCore_|null|TextureCoreを保存します。|

## Propertys
|名前|属性|get|set|
|:--|:--|:--|:--|
|**Gh**|_public int_|textureCore.Gh|グラフィックハンドルを返します。|

## Functions
|名前|属性|概要|
|:--|:--|:--|
|**Texture(TextureCore _textureCore)**|_public_|TextureCoreの参照数を増やします。|
|**Clone()**|_public Texture_|複製します。|
|**Dispose()**|_public void_|TextureCoreの参照数を1減らします。|
|**Dispose(bool isFinalize)**|_private void_|実際の終了処理の実行。|
|**~Texture()**|||