## Description
このクラスは[Colision](https://github.com/folklorecrysisprogrammer/folklorecrisis/wiki/Colision)を継承しています。

***

## Variables
|名前|属性|初期値|概要|
|:--|:--|:--|:--|
|**color**|_private uint_|DX.GetColor(255,255,255)|文字の色情報。|
|**rect**|_private [Size](https://github.com/folklorecrysisprogrammer/folklorecrisis/wiki/Size)_||文字列の長さ。|
|**text**|_private string_||表示する文字列。|

## Propertys
|名前|属性|概要|
|:--|:--|:--|
|**Color**|_public uint_|colorの値を取得、代入します。|
|**Text**|_public string_|textの値を取得、代入します。<br>また、文字列の横幅を更新します。|

## Functions
|名前|属性|概要|
|:--|:--|:--|
|**Letter(string _text,uint _color)**|_public_|_textと_colorを各プロパティに設定します。|
|**Letter(string _text)**|_public_|_textをプロパティに設定します。|
|**Letter()**|_public_||
|**Draw()**|_public sealed override void_|描画処理関数。|