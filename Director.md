## Description
ゲームの各シーンを管理するクラスです。

***

## Variables
|名前|属性|初期値|
|:--|:--|:--|
|**mainScene**|_static private [Scene](https://github.com/folklorecrysisprogrammer/folklorecrisis/wiki/Scene)_||現在のシーン。|
|**nextScene**|_static private [Scene](https://github.com/folklorecrysisprogrammer/folklorecrisis/wiki/Scene)_||次に切り替えるシーン。|

## Propertys
|名前|属性|概要|
|:--|:--|:--|
|**SoundCache**|_static public SoundCache_||
|**TextureAtlasCache**|_static public TextureAtlasCache_||
|**TextureCache**|_static public TextureCache_||

## Functions
|名前|属性|概要|
|:--|:--|:--|
|**GetScene()**|_static public [Scene](https://github.com/folklorecrysisprogrammer/folklorecrisis/wiki/Scene)_|mainSceneの値を返します。|
|**ChangeScene([Scene](https://github.com/folklorecrysisprogrammer/folklorecrisis/wiki/Scene) nextScene)**|_static public void_|メインシーンをDisposeして、次のシーンに切り替えます。|
|**init()**|_static public void_|DXライブラリの簡易初期化を行います。|
|**StartLoop([Scene](https://github.com/folklorecrysisprogrammer/folklorecrisis/wiki/Scene) _mainScene)**|_static public void_|メインループを起動します。|
|**MainLoop()**|_static private void_|メインループ。|
|**Director()**|_static_|静的コンストラクタ。|
