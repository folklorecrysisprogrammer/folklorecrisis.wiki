# このページは編集途中の物です。

## Description
このクラスは[Coroutine](https://github.com/folklorecrysisprogrammer/folklorecrisis/wiki/Coroutine)と[IDisposable](https://msdn.microsoft.com/ja-jp/library/system.idisposable(v=vs.110).aspx)を継承しています。

***

## Variables
|名前|属性|概要|
|:--|:--|:--|
|**components**|_List<Corotine>_|Corotine型のリストです。|
|**tag**|_public virtual int_|まだ実装中です。|
|**localPos**|_protected Vect_||
|**offsetPos**|_public Vect_||
|**xAxes**|_private Vect_||
|**anchor**|_public Vect_||
|**angle**|_protected double_||
|**scale**|_protected Vect_||
|**opacity**|_private byte_||
|**turnFlag**|_public int_||
|**drawFlag**|_private bool_||
|**pauseFlag**|_private bool_||

## Functions
|名前|属性|概要|
|:--|:--|:--|
|**AddComponent**|_public void_|componentsにCorotine型のクラスを追加します。|
|**DrawEnable**|_public virtual void_|{ drawFlag = true; }|
|**DrawDisable**|_public virtual void_|{ drawFlag = false; }|
|**Pause**|_public virtual void_|{ pauseFlag = true; }|
|**Resume**|_public virtual void_|{ pauseFlag = false; }|
|**LoopDo**|_public virtual void_|コルーチン+コンポーネント実行|
|**Dispose**|_public void_|終了処理（公開）|
|**Dispose([bool_1])**|_protected virtual void_|終了処理（内部）、継承用|
|**~GameObject**|void|Dispose(true)|

## Propertys
|名前|属性|get|set|
|:--|:--|:--|:--|
|**Tag**|_public virtual int_|tag|tag = value|
|**LocalPos**|_public Vect_|localPos|localPos = value; UpdateLocalPos()|
|**LocalPosX**|_public double_|localPos.x|localPos.x = value; UpdateLocalPos()|
|**LocalPosY**|_public double_|localPos.y|localPos.y = value; UpdateLocalPos()|
|**XAxes**|_public Vect_|xAxes|xAxes = value|
|**YAxes**|_public Vect_|new Vect(-xAxes.y, xAxes.x)||
|**Angle**|_public virtual double_|angle|angle = value; UpdateAngle()|
|**Scale**|_public Vect_|scale|scale = value; UpdateScale()|
|**Opacity**|_public virtual byte_|opacity|opacity = value|
|**DrawFlag**|_public bool_|drawFlag||
|**DisposedFlag**|_public bool_|disposedFlag||
