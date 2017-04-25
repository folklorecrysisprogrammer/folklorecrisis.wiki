## Description
このクラスは、[Coroutine](https://github.com/folklorecrysisprogrammer/folklorecrisis/wiki/Coroutine)と[GameObject](https://github.com/folklorecrysisprogrammer/folklorecrisis/wiki/GameObject)を継承しています。<br>
また、主な継承先として[Anime](https://github.com/folklorecrysisprogrammer/folklorecrisis/wiki/Anime)、[Button](https://github.com/folklorecrysisprogrammer/folklorecrisis/wiki/Button)があります。

[GameObject](https://github.com/folklorecrysisprogrammer/folklorecrisis/wiki/GameObject)を継承したクラスに取り付けて機能拡張する。<br>
動的な性質なのでプログラムの柔軟性が上がるメリットがある。<br>
OwnerTypeを指定することで取り付け対象の型をある程度制限できる。<br>


***

## Variables
|名前|属性|初期値|概要|
|:--|:--|:--|:--|
|**owner**|_protected OwnerType_||取り付け対象のクラスを保存します。|

## Functions
|名前|属性|概要|
|:--|:--|:--|
|**Attach(OwnerType _owner)**|_public void_|コンポーネントを取り付けます。|