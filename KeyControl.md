## Description
キー判定をし、イベント、キーの状態を管理するクラスです。

***

## Variables
|名前|属性|初期値|概要|
|:--|:--|:--|:--|
|**keyList**|_static Dictionary<int,Key>_|new Dictionary<int, Key>()|キーリスト。|
|**MouseList**|_static Dictionary<int, Mouse>_|new Dictionary<int, Mouse>()|マウスクリックリスト。|

## Functions
|名前|属性|概要|
|:--|:--|:--|
|**AddButtonEvent(ButtonType bt,int keyCode,Action func)**|_static public void_|Buttonイベントに関数を追加します。|
|**DeleteButtonEvent(ButtonType bt,int keyCode,Action func)**|_static public void_|Buttonイベントから関数を削除します。|
|**AddMouseButtonEvent(ButtonType bt,int keyCode,Action func)**|_static public void_|MouseButtonイベントに関数を追加します。|
|**DeleteMouseButtonEvent(ButtonType bt,int keyCode,Action func)**|_static public void_|MouseButtonイベントから関数を削除します。|
|**ResistKey(int keycode)**|_static public void_|使用するキーを登録。|
|**ResistMouse(int keycode)**|_static public void_|使用するマウスボタンを登録。|
|**GiveKey(int keycode)**|_static public int_|特定キーの状態を得る。|
|**GiveMouse(int keycode)**|_static public int_|特定マウスの状態を得る。|
|**UpdateKey()**|_static internal void_|各種ボタンの状態を監視、更新し、イベントを呼ぶ。|
