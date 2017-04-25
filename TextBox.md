## Description
このクラスは[Colision](https://github.com/folklorecrysisprogrammer/folklorecrisis/wiki/Colision)を継承しています。

***

## Variables
|名前|属性|初期値|概要|
|:--|:--|:--|:--|
|**color**|_private uint_|DX.GetColor(50,50,50)|文字の色。|
|**curColor**|_private uint_|DX.GetColor(255,100,255)|カーソルの色。|
|**imeCurColor**|_private uint_|DX.GetColor(0,255,255)|IME使用時のカーソルの色。|
|**imeLineColor**|_private uint_|DX.GetColor(0,155,0)|IME使用時の変換文字列の下線の色。|
|**imeSelectColor**|_private uint_|DX.GetColor(200,100,100)|IME使用時の選択対象の変換候補文字列の色。|
|**imeModeColor**|_private uint_|DX.GetColor(50,255,50)|IME使用時の入力モード文字列の色。|
|**edgeColor**|_private uint_|DX.GetColor(255,255,200)|入力文字列の縁の色。|
|**imeSelectEdgeColor**|_private uint_|DX.GetColor(20,20,200)|IME使用時の選択対象の変換候補文字列の縁の色。|
|**imeModeEdgeColor**|_private uint_|DX.GetColor(100,100,100)|IME使用時の入力モード文字列の縁の色。|
|**imeSelectWinEdgeColor**|_private uint_|DX.GetColor(100,100,100)|IME使用時の変換候補ウィンドウの縁の色。|
|**imeSelectWinFColor**|_private uint_|DX.GetColor(100,100,100)|IME使用時の変換候補ウィンドウの下地の色。|
|**selectBackColor**|_private uint_|DX.GetColor(0,50,150)|入力文字列の選択部分の周りの色。|
|**selectColor**|_private uint_|DX.GetColor(200,200,0)|入力文字列の選択部分の色。|
|**selectEdgeColor**|_private uint_|DX.GetColor(100,100,100)|入力文字列の選択部分の縁の色。|
|**imeColor**|_private uint_|DX.GetColor(200,20,200)|IME使用時の入力文字列の色。|
|**rect**|_private [Size](https://github.com/folklorecrysisprogrammer/folklorecrisis/wiki/Size)_||文字列の縦横幅。|
|**DrawWidth**|_public double_||描画の横幅。|
|**DrawHeight**|_public const double_|16|描画の縦幅。|
|**keyHandle**|_private int_|DX.MakeKeyInput(10000, DX.FALSE, DX.FALSE, DX.FALSE)|キー入力用ハンドル。|
|**inputFlag**|_private bool_|false|キー入力中か判断するフラグ。|
|**text**|_private string_|""|表示する文字列。|
|**strb**|_private StringBuilder_|new StringBuilder(10000)|入力可能サイズ。|

## Propertys
|名前|属性|概要|
|:--|:--|:--|
|**Color**|_public uint_|colorの値を取得、代入します。|
|**Text**|_public string_|textの値を取得、代入します。<br>また、新たに文字列の横幅を更新します。|

## Functions
|名前|属性|概要|
|:--|:--|:--|
|**StartInput()**|_public void_|キー入力開始。|
|**TextBox(string _text,uint _color)**|_public_|_textと_colorを各プロパティに設定し、SetInputColor()を実行します。|
|**TextBox(string _text)**|_public_|_textをプロパティに設定し、SetInputColor()を実行します。|
|**TextBox()**|_public_|SetInputColor()を実行します。|
|**SetInputColor()**|_private void_|上記に列挙された文字色やIMEなどの色設定を適用します。|
|**Draw()**|_public sealed override void_|描画関数。|