## Description
このクラスは[Coroutine](https://github.com/folklorecrysisprogrammer/folklorecrisis/wiki/Coroutine)と[IDisposable](https://msdn.microsoft.com/ja-jp/library/system.idisposable(v=vs.110).aspx)を継承しています。<br>
また、主な継承先として[Node](https://github.com/folklorecrysisprogrammer/folklorecrisis/wiki/Node)、[Component](https://github.com/folklorecrysisprogrammer/folklorecrisis/wiki/component)があります。

ゲームで使用するオブジェクトの基底クラスです。<br>
毎フレーム行う処理がある場合、Update()をオーバーライドする事が出来ます。

***

## Variables
|名前|属性|初期値|概要|
|:--|:--|:--|:--|
|**components**|_List<[Coroutine](https://github.com/folklorecrysisprogrammer/folklorecrisis/wiki/Coroutine)>_|new List<[Coroutine](https://github.com/folklorecrysisprogrammer/folklorecrisis/wiki/Coroutine)>()|コンポーネントのリストです。|
|**tag**|_public virtual int_|0|まだ実装中です。|
|**localPos**|_protected [Vect](https://github.com/folklorecrysisprogrammer/folklorecrisis/wiki/Vect)_||ローカル座標。|
|**offsetPos**|_public [Vect](https://github.com/folklorecrysisprogrammer/folklorecrisis/wiki/Vect)_||オフセット座標。|
|**xAxes**|_private [Vect](https://github.com/folklorecrysisprogrammer/folklorecrisis/wiki/Vect)_|new [Vect](https://github.com/folklorecrysisprogrammer/folklorecrisis/wiki/Vect)(1,0)|X軸。|
|**anchor**|_public [Vect](https://github.com/folklorecrysisprogrammer/folklorecrisis/wiki/Vect)_|new [Vect](https://github.com/folklorecrysisprogrammer/folklorecrisis/wiki/Vect)(0,0)|基準点座標（0～1で指定。0.5で中心）|
|**angle**|_protected double_|0|回転角度（度数法）|
|**scale**|_protected [Vect](https://github.com/folklorecrysisprogrammer/folklorecrisis/wiki/Vect)_|new [Vect](https://github.com/folklorecrysisprogrammer/folklorecrisis/wiki/Vect)(1.0,1.0)|拡大率（1.0で100%）|
|**opacity**|_private byte_|255|不透明度(0～255)|
|**turnFlag**|_public int_|DX.FALSE|反転描画の有効・無効。|
|**drawFlag**|_private bool_|true|描画の有効・無効。|
|**pauseFlag**|_private bool_|false|コルーチンとコンポーネントの、一時停止有効・無効。|
|**disposedFlag**|_private bool_|false|Dispose()が呼ばれたかどうかを受け取ります。|

## Propertys
|名前|属性|概要|
|:--|:--|:--|
|**Tag**|_public virtual int_|tagの値を取得、代入をします。|
|**LocalPos**|_public [Vect](https://github.com/folklorecrysisprogrammer/folklorecrisis/wiki/Vect)_|localPosの値を取得、代入をします。<br>代入時、UpdateLocalPos()を実行します。|
|**LocalPosX**|_public double_|localPos.xの値を取得、代入をします。<br>代入時、UpdateLocalPos()を実行します。|
|**LocalPosY**|_public double_|localPos.yの値を取得、代入をします。<br>代入時、UpdateLocalPos()を実行します。|
|**XAxes**|_public [Vect](https://github.com/folklorecrysisprogrammer/folklorecrisis/wiki/Vect)_|xAxesの値を取得、代入をします。|
|**YAxes**|_public [Vect](https://github.com/folklorecrysisprogrammer/folklorecrisis/wiki/Vect)_|new [Vect](https://github.com/folklorecrysisprogrammer/folklorecrisis/wiki/Vect)(-xAxes.y,xAxes.x)を取得します。|
|**Angle**|_public virtual double_|angleの値を取得、代入をします。<br>代入時、UpdateAngle()を実行します。|
|**Scale**|_public [Vect](https://github.com/folklorecrysisprogrammer/folklorecrisis/wiki/Vect)_|scaleの値を取得、代入をします。<br>代入時、UpdateScale()を実行します。|
|**Opacity**|_public virtual byte_|opacityの値を取得、代入をします。|
|**DrawFlag**|_public bool_|drawFlagの値を取得します。|
|**DisposedFlag**|_public bool_|disposedFlagの値を取得します。|
|**ScaleX**|_public double_|scale.xの値を取得、代入します。|
|**ScaleY**|_public double_|scale.yの値を取得、代入します。|

## Functions
|名前|属性|概要|
|:--|:--|:--|
|**AddComponent(Coroutine component)**|_internal void_|componentsに[Corotine](https://github.com/folklorecrysisprogrammer/folklorecrisis/wiki/Corotine)型のクラスを追加します。|
|**DrawEnable()**|_public virtual void_|描画を有効にします。|
|**DrawDisable()**|_public virtual void_|描画を無効にします。|
|**Pause()**|_public virtual void_|コルーチンとコンポーネントを一時停止します。|
|**Resume()**|_public virtual void_|コルーチンとコンポーネントの一時停止を解除します。|
|**LoopDo()**|_public virtual void_|Update()を実行します。|
|**Dispose()**|_public void_|Dispose(false)を実行します。|
|**Dispose(bool isFinalize)**|_protected virtual void_|実際の終了を実行します。|
|**~GameObject()**||Dispose(true)|
|**Draw()**|_public virtual void_|描画する関数です。<br>任意にオーバーライド出来ます。<br>この関数内で描画した場合、レイヤーの関係が反映され、drawFlagがtrueの時に呼ばれます。|
||||
|**UpdateAngle()**|_protected virtual void_|Angleが変更された場合に実行される。|
|**UpdateLocalPos()**|_protected virtual void_|LocalPosが変更された場合に実行される。|
|**UpdateScale()**|_protected virtual void_|Scaleが変更された場合に実行される。|
