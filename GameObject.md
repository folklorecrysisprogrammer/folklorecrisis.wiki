# このページは編集途中の物です。

## Description
このクラスは[Coroutine](https://github.com/folklorecrysisprogrammer/folklorecrisis/wiki/Coroutine)と[IDisposable](https://msdn.microsoft.com/ja-jp/library/system.idisposable(v=vs.110).aspx)を継承しています。

***

## Variables
|名前|属性|初期値|概要|
|:--|:--|:--|:--|
|**components**|_List<[Coroutine](https://github.com/folklorecrysisprogrammer/folklorecrisis/wiki/Coroutine)>_|new List<[Coroutine](https://github.com/folklorecrysisprogrammer/folklorecrisis/wiki/Coroutine)>()|Corotine型のリストです。|
|**tag**|_public virtual int_|0|まだ実装中です。|
|**localPos**|_protected Vect_|||
|**offsetPos**|_public Vect_|||
|**xAxes**|_private Vect_|new Vect(1,0)||
|**anchor**|_public Vect_|new Vect(0,0)||
|**angle**|_protected double_|0||
|**scale**|_protected Vect_|new Vect(1.0,1.0)||
|**opacity**|_private byte_|255||
|**turnFlag**|_public int_|DX.FALSE||
|**drawFlag**|_private bool_|true||
|**pauseFlag**|_private bool_|false||

## Propertys
|名前|属性|get|set|概要|
|:--|:--|:--|:--|:--|
|**Tag**|_public virtual int_|tag|tag = value||
|**LocalPos**|_public Vect_|localPos|localPos = value; UpdateLocalPos()||
|**LocalPosX**|_public double_|localPos.x|localPos.x = value; UpdateLocalPos()||
|**LocalPosY**|_public double_|localPos.y|localPos.y = value; UpdateLocalPos()||
|**XAxes**|_public Vect_|xAxes|xAxes = value||
|**YAxes**|_public Vect_|new Vect(-xAxes.y, xAxes.x)|||
|**Angle**|_public virtual double_|angle|angle = value; UpdateAngle()||
|**Scale**|_public Vect_|scale|scale = value; UpdateScale()||
|**Opacity**|_public virtual byte_|opacity|opacity = value||
|**DrawFlag**|_public bool_|drawFlag|||
|**DisposedFlag**|_public bool_|disposedFlag|||

## Functions
|名前|属性|概要|
|:--|:--|:--|
|**AddComponent()**|_public void_|componentsにCorotine型のクラスを追加します。|
|**DrawEnable()**|_public virtual void_|{ drawFlag = true; }|
|**DrawDisable()**|_public virtual void_|{ drawFlag = false; }|
|**Pause()**|_public virtual void_|{ pauseFlag = true; }|
|**Resume()**|_public virtual void_|{ pauseFlag = false; }|
|**LoopDo()**|_public virtual void_|コルーチン+コンポーネント実行|
|**Dispose()**|_public void_|終了処理（公開）|
|**Dispose(bool isFinalize)**|_protected virtual void_|終了処理（内部）、継承用|
|**~GameObject()**|_void_|Dispose(true)|
||||
|**UpdateAngle()**|_protected virtual void_|Angleが変更された場合に実行される。|
|**UpdateLocalPos()**|_protected virtual void_|LocalPosが変更された場合に実行される。|
|**UpdateScale()**|_protected virtual void_|Scaleが変更された場合に実行される。|
