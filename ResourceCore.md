## Description
何らかのリソースの参照数の管理とリソースの開放を担うクラス。

***

## Variables
|名前|属性|初期値|概要|
|:--|:--|:--|:--|
|**refCount**|_private int_|0|参照カウンタ。|

## Propertys
|名前|属性|概要|
|:--|:--|:--|
|**resourceData**|_internal ResourceDataT_|何らかのリソース。|

## Functions
|名前|属性|概要|
|:--|:--|:--|
|**NotUsingFree()**|_internal bool_|誰にも参照されてないならリソース開放する。|
|**Retain()**|_internal void_|参照を1増やす。|
|**Release()**|_internal void_|参照を1減らす。|
|**ResourceCore(ResourceDataT)**|_internal protected_|コンストラクタ|
|**ResourceFree()**|_internal abstract void_|リソース開放（オーバーライドしてください）|