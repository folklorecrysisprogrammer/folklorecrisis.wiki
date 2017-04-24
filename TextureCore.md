# このページは編集途中の物です。

## Description
このクラスは[IDisposable](https://msdn.microsoft.com/ja-jp/library/system.idisposable(v=vs.110).aspx)を継承しています。

***

## Variables
|名前|属性|初期値|概要|
|:--|:--|:--|:--|
|**refCount**|_private int_|0||

## Propertys
|名前|属性|get|set|
|:--|:--|:--|:--|
|**Gh**|_public int_|||

## Functions
|名前|属性|概要|
|:--|:--|:--|
|**NotUsing()**|_public bool_|何にも参照されていなければtrueを返します。|
|**Retain()**|_public void_|参照数を1増やします。|
|**Release()**|_public void_|参照数を1減らします。|
|**TextureCore(int _gh)**|_public_|コンストラクタ|
|**Dispose()**|_public void_|画像を解放します。|