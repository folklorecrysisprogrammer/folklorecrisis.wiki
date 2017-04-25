# このページは編集途中の物です。

## Description
このクラスは[GameObject](https://github.com/folklorecrysisprogrammer/folklorecrisis/wiki/GameObject)を継承しています。

[GameObject](https://github.com/folklorecrysisprogrammer/folklorecrisis/wiki/GameObject)に親子関係を設定出来る様に拡張したクラスです。<br>
毎フレームの処理は親ノードから先に呼ばれます。<br>
その後、子ノードはレイヤーが低い順から呼ばれ、終了処理はレイヤーの高い順から呼ばれます。<br>
子の親は1つだけですが、親は子をいくつも持つ事が出来ます。<br>
子の管理は[ChildList](https://github.com/folklorecrysisprogrammer/folklorecrisis/wiki/ChildList)が管理します。

***

## Variables
|名前|属性|概要|
|:--|:--|:--|
|**layer**|_private int_|レイヤーです。|
|**parent**|_private Node_|親ノードです。|
|**childList**|_private ChildList_|親ノードの子ノードリストです。|

## Propertys
|名前|属性|概要|
|:--|:--|:--|
|**Layer**|_public int_|layerの値を取得します。|
|**Parent**|_public Node_|parentを取得します。|
|**GlobalPos**|_public Vect_|parentのグローバル座標を取得します。|
|**GlobalAngle**|_public double_|parentのグローバル角度を取得します。<br>（度数法）|
|**GlobalOpacity**|_public byte_|parentのグローバル不透明度を取得します。(0～255)|
|**Angle**|_public override double_|angleの値を取得、代入します。代入時、UpdateXAxes()を実行します。|

## Functions
|名前|属性|概要|
|:--|:--|:--|
|**UpdateXAxes()**|_private void_|親・子ノード共にX軸を更新します。|
|**GetAllChildren()**|_public List<Node>_|子ノードのリストを返します。|
|**SetParent(Node _parent)**|_private void_|親ノードをセットします。|
|**AddChild(Node child,int _layer=0)**|_public void_|子ノードを追加します。|
|**RemoveChild(Node child)**|_public void_|子ノードを外します。|
|**RemoveFromParent()**|_public void_|親ノードから自分を外します。|
|**LoopDo()**|_public sealed override void_|親ノードと全ての子ノードのUpdateDo()とDraw()を実行します。|
|**Dispose(bool isFinalize)**|_protected override void_|親ノードと全ての子ノードの終了処理を実行します。|
|**DrawEnable()**|public sealed override void|親ノードと全ての子ノードの描画を有効にします。|
|**DrawDisable()**|public sealed override void|親ノードと全ての子ノードの描画を無効にします。|
|**Pause()**|_public sealed override void_|親ノードと全ての子ノードのUpdateDo()を停止します。|
|**Resume()**|_public sealed override void_|親ノードと全ての子ノードのUpdateDo()を再開します。|
||||
|**Attach()**|_protected virtual void_|親ノードに取り付けられた際に呼ばれる関数です。|
|**Detach()**|_protected virtual void_|親ノードから取り外された際に呼ばれる関数です。|