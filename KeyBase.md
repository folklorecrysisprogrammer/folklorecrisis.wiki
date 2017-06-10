## Description
ボタンのイベントのインターフェイスを提供するクラス。<br>
派生クラスには、キーやマウスのボタンイベントを取れるクラス。<br>
KeyクラスとMouseクラスがある。

***

## Variables
|名前|属性|初期値|概要|
|:--|:--|:--|:--|
|**buttonDown**|_private ButtonEvent_||押された瞬間に呼ばれるイベント。|
|**buttonKeepDown**|_private ButtonEvent_||押し続けてる時に呼ばれるイベント。|
|**buttonKeepUp**|_private ButtonEvent_||離し続けてる時に呼ばれるイベント。|
|**buttonUp**|_private ButtonEvent_||離した瞬間に呼ばれるイベント。|
|**keycode**|_public readonly int_||ボタンの識別コード。|

## Propertys
|名前|属性|概要|
|:--|:--|:--|
|**Count**|_public int_|何フレーム押したかカウントする。|

## Functions
|名前|属性|概要|
|:--|:--|:--|
|**KeyBase(int keycode)**|_protected_||
|**AddButtonEvent(ButtonType bt,Action func)**|_public void_|関数を追加。|
|**DeleteButtonEvent(ButtonType bt, Action func)**|_public void_|関数を削除。|
|**InvokeButtonDown()**|_public void_|各種イベントの実行|
|**InvokeButtonUp()**|_public void_||
|**InvokeButtonKeepDown()**|_public void_||
|**InvokeButtonKeepUp()**|_public void_||
|**Update()**|_public void_|ボタンの状態を監視し、更新し、イベントを呼ぶ関数。|
|**ButtonCheck()**|_protected abstract bool_|ボタンが押されたらtrueを返す関数。|