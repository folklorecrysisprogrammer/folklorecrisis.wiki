## Description
キー判定をし、イベント、キーの状態を管理するクラスです。

***

## Variables
|名前|属性|初期値|概要|
|:--|:--|:--|:--|
|**dxKeyCode**|_static int[]_||DXライブラリとenum KeyCodeとの互換性を保つための変数。|
|**buttonDown**|_static ButtonEvent[]_|new ButtonEvent[dxKeyCode.Length]|押された瞬間に呼ばれるイベント。|
|**buttonUp**|_static ButtonEvent[]_|new ButtonEvent[dxKeyCode.Length]|離した瞬間に呼ばれるイベント。|
|**buttonKeepUp**|_static ButtonEvent[]_|new ButtonEvent[dxKeyCode.Length]|離し続けている時に呼ばれるイベント。|
|**buttonKeepDown**|_static ButtonEvent[]_|new ButtonEvent[dxKeyCode.Length]|押し続けている時に呼ばれるイベント。|
|**keyData**|_static int[]_|new int[dxKeyCode.Length]|キー入力状態を保持する変数。|

## Functions
|名前|属性|概要|
|:--|:--|:--|
|**AddButtonEvent(ButtonType bt,KeyCode k,ButtonEvent.Handler h)**|_static public void_|Buttonイベントに関数を追加します。|
|**DeleteButtonEvent(ButtonType bt,KeyCode k,ButtonEvent.Handler h)**|_static public void_|Buttonイベントから関数を削除します。|
|**GiveKey(KeyCode k)**|_static public int_|特定キーの状態を返します。|
|**GetKey()**|_static public void_|メインループで呼び出すべき処理。|

>**KeyCode**
>_public enum_<br>
>キーコードの定義です。

>**ButtonType**
>_public enum_<br>
>ボタン状態の定義です。

>**ButtonEvent**
>_public struct_<br>
>ボタンイベントの構造体です。
>>**Handler()** _public delegate void_<br>
>>**Event** _public event_<br>
>>**EventDo()** _public void_