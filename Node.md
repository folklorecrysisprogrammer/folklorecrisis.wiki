## Description
このクラスは[GameObject](https://github.com/folklorecrysisprogrammer/folklorecrisis/wiki/GameObject)を継承しています。<br>
また、主な継承先として[Colision](https://github.com/folklorecrysisprogrammer/folklorecrisis/wiki/Colision)、[Scene](https://github.com/folklorecrysisprogrammer/folklorecrisis/wiki/Scene)があります。

[GameObject](https://github.com/folklorecrysisprogrammer/folklorecrisis/wiki/GameObject)に親子関係を設定出来る様に拡張したクラスです。<br>
毎フレームの処理は親Nodeから先に呼ばれます。<br>
その後、子Nodeはレイヤーが低い順から呼ばれ、終了処理はレイヤーの高い順から呼ばれます。<br>
子の親は1つだけですが、親は子をいくつも持つ事が出来ます。<br>
子の管理は[ChildList](https://github.com/folklorecrysisprogrammer/folklorecrisis/wiki/ChildList)が管理します。

***

## Variables
|名前|属性|概要|
|:--|:--|:--|
|**layer**|_private int_|レイヤーです。|
|**parent**|_private Node_|親Nodeです。|
|**childList**|_private [ChildList](https://github.com/folklorecrysisprogrammer/folklorecrisis/wiki/ChildList)_|親Nodeの子Nodeリストです。|

## Propertys
|名前|属性|概要|
|:--|:--|:--|
|**Layer**|_public int_|layerの値を取得します。|
|**Parent**|_public Node_|parentを取得します。|
|**GlobalPos**|_public [Vect](https://github.com/folklorecrysisprogrammer/folklorecrisis/wiki/Vect)_|parentのグローバル座標を取得します。|
|**GlobalAngle**|_public double_|parentのグローバル角度を取得します。<br>（度数法）|
|**GlobalOpacity**|_public byte_|parentのグローバル不透明度を取得します。(0～255)|
|**Angle**|_public override double_|angleの値を取得、代入します。代入時、UpdateXAxes()を実行します。|

## Functions
|名前|属性|概要|
|:--|:--|:--|
|**UpdateXAxes()**|_private void_|親・子Node共にX軸を更新します。|
|**GetAllChildren()**|_public List<[Node](https://github.com/folklorecrysisprogrammer/folklorecrisis/wiki/Node)>_|子Nodeのリストを返します。|
|**SetParent(Node _parent)**|_private void_|親Nodeをセットします。|
|**AddChild(Node child,int _layer=0)**|_public void_|子Nodeを追加します。|
|**RemoveChild(Node child)**|_public void_|子Nodeを外します。|
|**RemoveFromParent()**|_public void_|親Nodeから自分を外します。|
|**LoopDo()**|_public sealed override void_|親・子NodeのUpdate()とDraw()を実行します。|
|**Dispose(bool isFinalize)**|_protected override void_|親・子Nodeの終了処理を実行します。|
|**DrawEnable()**|public sealed override void|親・子Nodeの描画を有効にします。|
|**DrawDisable()**|public sealed override void|親・子Nodeの描画を無効にします。|
|**Pause()**|_public sealed override void_|親・子NodeのUpdateDo()を停止します。|
|**Resume()**|_public sealed override void_|親・子NodeのUpdateDo()を再開します。|
|**ChangeGlobalPos(Vect localPos)**|_public Vect_|ローカル座標をグローバル座標に変換。|
|**ChangeLocalPos(Vect globalPos)**|_public Vect_|グローバル座標をローカル座標に変換。|
||||
|**Attach()**|_protected virtual void_|親Nodeに取り付けられた際に呼ばれる関数です。|
|**Detach()**|_protected virtual void_|親Nodeから取り外された際に呼ばれる関数です。|