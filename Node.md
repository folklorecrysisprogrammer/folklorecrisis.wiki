# このページは編集途中の物です。

## Description
このクラスは[GameObject](https://github.com/folklorecrysisprogrammer/folklorecrisis/wiki/GameObject)を継承しています。

***

## Variables
|名前|属性|概要|
|:--|:--|:--|
|**layer**|_private int_||
|**parent**|_private Node_||
|**childList**|_private ChildList_||

## Propertys
|名前|属性|get|set|
|:--|:--|:--|:--|
|**Layer**|_public int_|layer||
|**Parent**|_public Node_|parent||
|**GlobalPos**|_public Vect_|||
|**GlobalAngle**|_public double_|||
|**GlobalOpacity**|_public byte_|||
|**Angle**|_public override double_|angle|base.Angle = value; UpdateXAxes()|

## Functions
|名前|属性|概要|
|:--|:--|:--|
|**UpdateXAxes()**|_private void_|X軸を更新します。|
|**GetAllChildren()**|_public List<Node>_|return childList.GetList()|
|**SetParent(Node _parent)**|_private void_|親Nodeをセットします。|
|**AddChild(Node child,int _layer=0)**|_public void_|子を追加します。|
|**RemoveChild(Node child)**|_public void_|子を外します。|
|**RemoveFromParent()**|_public void_|親から自分を外します。|
|**LoopDo()**|_public sealed override void_|毎ループ行われる処理。|
|**Dispose(bool isFinalize)**|_protected override void_|終了処理|
|**DrawEnable()**|public sealed override void|描画有効化|
|**DrawDisable()**|public sealed override void|描画無効化|
|**Pause()**|_public sealed override void_|一時停止|
|**Resume()**|_public sealed override void_|再開|
||||
|**Attach()**|_protected virtual void_|親に取り付けられた際に呼ばれる関数です。|
|**Detach()**|_protected virtual void_|親から取り外された際に呼ばれる関数です。|

>**LayerNode** _struct_
>layerを保存する形式。
>>**node** _public Node_<br>
>>**layer** _public readonly int_<br>
>>**LayerNode(Node _node)** _public_