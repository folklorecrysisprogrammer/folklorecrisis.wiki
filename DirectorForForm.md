## Description
ゲームのシーン管理をするクラスです。<br>
Formと連携したい時にはDirectorではなく、このクラスを使用してください。

***

## Variables
|名前|属性|初期値|概要|
|:--|:--|:--|:--|
|**subSceneList**|_static private [SubSceneList](https://github.com/folklorecrysisprogrammer/folklorecrisis/wiki/SubSceneList)_|new SubSceneList()|シーンリスト。|

## Functions
|名前|属性|概要|
|:--|:--|:--|
|**init(From mainForm)**|_static public void_|フォームと連携してDXライブラリの簡易初期化を行います。|
|**StartLoop(Form mainForm,[Scene](https://github.com/folklorecrysisprogrammer/folklorecrisis/wiki/Scene) _mainScene)**|_static public void_|_mainSceneを追加した後、フォームと連携してメインループを起動します。|
|**StartLoop(Form mainForm)**|_static public void_|フォームと連携してメインループを起動します。|
|**MainLoop(Form mainForm)**|_static private void_|フォームと連携するメインループ。|
|**AddSubScene([Scene](https://github.com/folklorecrysisprogrammer/folklorecrisis/wiki/Scene) scene)**|_static public void_|サブシーンを追加。|
|**RemoveSubScene([Scene](https://github.com/folklorecrysisprogrammer/folklorecrisis/wiki/Scene) scene)**|_static public void_|サブシーンを外す。|