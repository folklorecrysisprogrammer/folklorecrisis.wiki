# このページは編集途中の物です。

## Description
このクラスは[Colision](https://github.com/folklorecrysisprogrammer/folklorecrisis/wiki/Colision)を継承しています。

***

## Variables
|名前|属性|初期値|概要|
|:--|:--|:--|:--|
|**color**|_private uint_|DX.GetColor(50,50,50)||
|**curColor**|_private uint_|DX.GetColor(255,100,255)||
|**imeCurColor**|_private uint_|DX.GetColor(0,255,255)||
|**imeLineColor**|_private uint_|DX.GetColor(0,155,0)||
|**imeSelectColor**|_private uint_|DX.GetColor(200,100,100)||
|**imeModeColor**|_private uint_|DX.GetColor(50,255,50)||
|**edgeColor**|_private uint_|DX.GetColor(255,255,200)||
|**imeSelectEdgeColor**|_private uint_|DX.GetColor(20,20,200)||
|**imeModeEdgeColor**|_private uint_|DX.GetColor(100,100,100)||
|**imeSelectWinEdgeColor**|_private uint_|DX.GetColor(100,100,100)||
|**imeSelectWinFColor**|_private uint_|DX.GetColor(100,100,100)||
|**selectBackColor**|_private uint_|DX.GetColor(0,50,150)||
|**selectColor**|_private uint_|DX.GetColor(200,200,0)||
|**selectEdgeColor**|_private uint_|DX.GetColor(100,100,100)||
|**imeColor**|_private uint_|DX.GetColor(200,20,200)||
|**rect**|_private Size_||文字列の縦横幅|
|**DrawWidth**|_public doubl_|||
|**DrawHeight**|_public const double_|16||
|**keyHandle**|_private int_|DX.MakeKeyInput(10000, DX.FALSE, DX.FALSE, DX.FALSE)||
|**inputFlag**|_private bool_|false||
|**text**|_private string_|""||
|**strb**|_private StringBuilder_|new StringBuilder(10000)||

## Propertys
|名前|属性|get|set|
|:--|:--|:--|:--|
|**Color**|_public uint_|color|color=value|
|**Text**|_public string_|text|text=value;rect.Width = DX.GetDrawStringWidth(text, text.Length)|

## Functions
|名前|属性|概要|
|:--|:--|:--|
|**StartInput()**|_public void_|キー入力開始。|
|**TextBox(string _text,uint _color)**|_public_|コンストラクタ|
|**TextBox(string _text)**|_public_||
|**TextBox()**|_public_||
|**SetInputColor()**|_private void_||
|**Draw()**|_public sealed override void_|描画関数。|