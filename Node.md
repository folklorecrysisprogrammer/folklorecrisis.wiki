# このページは編集途中の物です。

## Description
このクラスは[GameObject](https://github.com/folklorecrysisprogrammer/folklorecrisis/wiki/GameObject)とを継承しています。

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
|**GlobalPos**|_public Vect_|Atode||
|**GlobalAngle**|_public double_|Atode||
|**GlobalOpacity**|_public byte_|Atode||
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