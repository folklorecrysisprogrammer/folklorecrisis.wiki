## Description

***

## Variables
|名前|属性|初期値|概要|
|:--|:--|:--|:--|
|**s**|_private Sound_|null|サウンドクラス。|
|**soundHandle**|_private int_|-1|サウンドハンドル。|
|**soundType**|_private SOUNDTYPE_||サウンドタイプ。|
|**vVolume**|_private float_|||
|**remainFrame**|_private int_|||

## Propertys
|名前|属性|概要|
|:--|:--|:--|
|**PanVal**|_public int_||
|**Playtype**|_public PLAYTYPE_||
|**Volume**|_public float_||

## Functions
|名前|属性|概要|
|:--|:--|:--|
|**SoundPlayer(string filePath,SOUNDTYPE st)**|_public_|コンストラクタ（ファイルパスを受け取る）|
|**PlaySound()**|_public void_|所持サウンドハンドルの楽曲を再生（初めから再生）|
|**PlayBGM()**|_private void_||
|**PlaySE()**|_private void_||
|**ContinueSound()**|_public void_|所持サウンドハンドルの楽曲を再生（続きから再生）|
|**StopSound()**|_public void_|所持サウンドハンドルの楽曲を停止。|
|**IsPlaySound()**|_public bool_|現在、曲を再生中？|
|**ChangePan(int panPal)**|_public void_|パンの値を設定（-255～255）|
|**ChangeVolume(float vol)**|_public void_|ボリュームの設定（0～255）|
|**SetLoopPosMillSec(int millSce)**|_public void_|ループ開始位置を設定（mSec）|
|**GetSoundCurrentPosition()**|_public int_|再生位置を取得（バイト単位で取得する）|
|**FadeinSound(int frame, int volume)**|_public void_|フェードイン|
|**FadeoutSound(int frame)**|_public void_|フェードアウト|
|**Update()**|_public sealed override void_|更新処理|
|**Dispose(bool isFinalize)**|_protected override void_|終了処理|