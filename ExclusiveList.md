## Description
排他制御可能なList。<br>
このクラスは、外部からListTypeとItemTypeを受け取ります。

継承先として、[ChildList](https://github.com/folklorecrysisprogrammer/folklorecrisis/wiki/ChildList)、[SubSceneList](https://github.com/folklorecrysisprogrammer/folklorecrisis/wiki/SubSceneList)があります。

***

## Variables
|名前|属性|初期値|概要|
|:--|:--|:--|:--|
|**list**|_protected ListType_|new ListType()|排他制御対象のリスト。|
|**moveItemList**|_private List<_MoveItem_>_|new List<_MoveItem_>()|リストの移動予約。|
|**lockCount**|_int_|0|要素の追加・削除しないためのロックのカウント。|

## Functions
|名前|属性|概要|
|:--|:--|:--|
|**Lock()**|_public void_|lockCountをインクリメントします。|
|**UnLock()**|_public void_|lockCountをデクリメントし、lockCountが0の場合、Merge関数を実行します。|
|**Add(ItemType item)**|_protected abstract void_|リストに追加する。|
|**Remove(ItemType item)**|_protected abstract void_|リストから削除する。|
|**AddCheck**|_public void_|リストに追加するNodeを予約する。|
|**RemoceCheck**|_public void_|リストから削除するNodeを予約する。|
|**Merge()**|_private void_|予約していた追加・削除を実行する。|

## Structs
>**MoveItem**
>_private_<br>
>予約するのに使用する保存形式です。
>>_public ItemType_ **item**<br>
>>_public enum_ **Mode** = {add,remove}<br>
>>_public Mode_ **mode**<br>
>>_public_ **MoveItem(ItemType _item,Mode _mode)**<br>