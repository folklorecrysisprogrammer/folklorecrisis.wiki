# このページは編集途中の物です。

## Description
このクラスは[Colision](https://github.com/folklorecrysisprogrammer/folklorecrisis/wiki/Colision)を継承しています。

***

## Variables
|名前|属性|初期値|概要|
|:--|:--|:--|:--|
|**color**|_private uint_|DX.GetColor(255,255,255)|文字の色情報。|
|**rect**|_private　Size_||文字列の長さ。|
|**text**|_private string_||表示する文字列。|

## Propertys
|名前|属性|get|set|
|:--|:--|:--|:--|
|**Color**|_public uint_|color|color=value|
|**Text**|_public string_|text|text=value; rect.Width = DX.GetDrawStringWidth(text,text.Length)|

## Functions
|名前|属性|概要|
|:--|:--|:--|
|**Letter(string _text,uint _color)**|_public_|コンストラクタ。|
|**Letter(string _text)**|_public_||
|**Letter()**|_public_||
|**Draw()**|_public sealed override void_|描画処理関数。|