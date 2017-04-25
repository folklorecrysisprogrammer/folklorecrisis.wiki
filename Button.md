# このページは編集途中の物です。

## Description
このクラスは[Component](https://github.com/folklorecrysisprogrammer/folklorecrisis/wiki/Component)を継承しています。<br>
また、このクラスは[Colision](https://github.com/folklorecrysisprogrammer/folklorecrisis/wiki/Colision)以外のクラスにはコンポーネントとして取り付けられません。

***

## Variables
|名前|属性|初期値|概要|
|:--|:--|:--|:--|
|**point**|_private Point_|new Point(new Node())|マウスポインタの位置を保存します。|
|**MouseDown**|_public event Handler_||イベントハンドラーです。|

## Functions
|名前|属性|概要|
|:--|:--|:--|
|**Update()**|_public override IEnumerator_|クリックの判定を行います。|

## Delegate
|名前|属性|
|:--|:--|
|**Handler()**|_public delegate void_|