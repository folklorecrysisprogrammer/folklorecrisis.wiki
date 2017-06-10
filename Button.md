## Description
このクラスは[Component](https://github.com/folklorecrysisprogrammer/folklorecrisis/wiki/Component)を継承しています。<br>
また、このクラスは[Colision](https://github.com/folklorecrysisprogrammer/folklorecrisis/wiki/Colision)以外のクラスにはコンポーネントとして取り付けられません。

***

## Variables
|名前|属性|初期値|概要|
|:--|:--|:--|:--|
|**point**|_private [Point](https://github.com/folklorecrysisprogrammer/folklorecrisis/wiki/Point)_|new [Point](https://github.com/folklorecrysisprogrammer/folklorecrisis/wiki/Point)(new [Node](https://github.com/folklorecrysisprogrammer/folklorecrisis/wiki/Node)())|マウスポインタの位置を保存します。|

## Functions
|名前|属性|概要|
|:--|:--|:--|
|**IeUpdate()**|_public override IEnumerator_|クリックの判定を行います。|

## Handler
|名前|属性|
|:--|:--|
|**MouseDown**|_public event Handler_|