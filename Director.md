# このページは編集途中の物です。

## Description
ゲームの各シーンを管理するクラスです。

***

## Variables
|名前|属性|初期値|
|:--|:--|:--|
|**mainScene**|_static private Scene_||現在のシーン。|
|**subSceneList**|_static private SubSceneList_|new SubSceneList()||
|**nectScene**|_static private Scene_||次に切り替えるシーン。|

## Functions
|名前|属性|概要|
|:--|:--|:--|
|**GetScene()**|_static public Scene_|mainSceneの値を返します。|
|**ChangeScene(Scene nextScene)**|_static public void_|メインシーンをDisposeして、次のシーンに切り替えます。|
|**init()**|_static public void_|DXライブラリの簡易初期化を行います。|
|**init(From mainForm)**|_static public void_|フォームと連携してDXライブラリの簡易初期化を行います。|
|**StartLoop(Scene _mainScene)**|_static public void_|メインループを起動します。|
|**AddSubScene(Scene scene)**|_static public void_|サブシーンを追加。|
|**RemoveSubScene()**|_static public void_|サブシーンを外す。|
|**StartLoop(Form mainForm,Scene _mainScene)**|_static public void_|フォームと連携してメインループを起動します。|
|**MainLoop()**|_static private void_|メインループ。|
|**MainLoop(Form mainForm)**|_static private void_|フォームと連携するメインループ。|