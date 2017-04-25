## Description
このクラスは[ExclusiveList](https://github.com/folklorecrysisprogrammer/folklorecrisis/wiki/ExclusiveList)と[Node](https://github.com/folklorecrysisprogrammer/folklorecrisis/wiki/Node)を継承しています。

***

## Functions
|名前|属性|概要|
|:--|:--|:--|
|**ChildLoopDo()**|_public void_|全ての子NodeのLoopDo()を呼ぶ。|
|**DisposeAllChildren()**|_public void_|全ての子を終了する。|
|**Add(LayerNode child)**|_protected override void_|リストにNodeを追加する。|
|**Remove(LayerNode child)**|_protected override void_|リストにNodeを削除する。|
|**GetList()**|_public List<[Node](https://github.com/folklorecrysisprogrammer/folklorecrisis/wiki/Node)>_|全ての子Nodeを渡す。|

>**LayerNode** _struct_
>layerを保存する形式。
>>**node** _public [Node](https://github.com/folklorecrysisprogrammer/folklorecrisis/wiki/Node)_<br>
>>**layer** _public readonly int_<br>
>>**LayerNode([Node](https://github.com/folklorecrysisprogrammer/folklorecrisis/wiki/Node) _node)** _public_