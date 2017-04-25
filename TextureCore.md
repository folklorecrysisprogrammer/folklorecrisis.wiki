## Description
このクラスは[IDisposable](https://msdn.microsoft.com/ja-jp/library/system.idisposable(v=vs.110).aspx)を継承しています。

***

## Variables
|名前|属性|初期値|概要|
|:--|:--|:--|:--|
|**refCount**|_private int_|0|参照数のカウンタ。|

## Propertys
|名前|属性|概要|
|:--|:--|:--|
|**Gh**|_public int_|グラフィックハンドル。|

## Functions
|名前|属性|概要|
|:--|:--|:--|
|**NotUsing()**|_public bool_|何にも参照されていなければtrueを返します。|
|**Retain()**|_public void_|参照数を1増やします。|
|**Release()**|_public void_|参照数を1減らします。|
|**TextureCore(int _gh)**|_public_|_ghをprivateでGhに代入します。|
|**Dispose()**|_public void_|画像を解放します。|