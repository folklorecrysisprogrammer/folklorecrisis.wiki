## Description
このクラスは[Coroutine](https://github.com/folklorecrysisprogrammer/folklorecrisis/wiki/Coroutine)と[IDisposable](https://msdn.microsoft.com/ja-jp/library/system.idisposable(v=vs.110).aspx)を継承しています。

***

## Variables
|名前|属性|概要|
|:--|:--|:--|
|**components**|_List<Corotine>_|Corotine型のリストです。|
|**tag**|_public virtual int_||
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

## Class
|名前|属性|概要|
|:--|:--|:--|
        public Vect LocalPos { get { return localPos; }set { localPos = value; UpdateLocalPos(); } }
        public double LocalPosX { get { return localPos.x; }set { localPos.x = value; UpdateLocalPos(); } }
        public double LocalPosY { get { return localPos.y; }set { localPos.y = value; UpdateLocalPos(); } }
        public Vect XAxes { get { return xAxes; }set { xAxes = value; } }
        public Vect YAxes { get { return new Vect(-xAxes.y, xAxes.x); } }
        public virtual double Angle { get { return angle; } set { angle = value; UpdateAngle(); } }
        public Vect Scale { get { return scale; } set { scale = value; UpdateScale(); } }
        public virtual byte Opacity { get { return opacity; } set { opacity = value; } }
        public bool DrawFlag { get { return drawFlag;} }
        //描画を有効化
        public virtual void DrawEnable() { drawFlag = true; }
        //描画を無効化
        public virtual void DrawDisable() { drawFlag = false; }
        //一時停止
        public virtual void Pause(){ pauseFlag = true; }
        //再開
        public virtual void Resume() { pauseFlag = false; }
        public bool DisposedFlag { get { return disposedFlag; } } ~GameObject() { Dispose(true); }
