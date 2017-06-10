## Description
このクラスは[Component](https://github.com/folklorecrysisprogrammer/folklorecrisis/wiki/Component)を継承しています。<br>
また、このクラスは[Sprite](https://github.com/folklorecrysisprogrammer/folklorecrisis/wiki/Sprite)以外のクラスにはコンポーネントとして取り付けられません。

***

## Variables
|名前|属性|初期値|概要|
|:--|:--|:--|:--|
|**animeDataList**|_Dictionary<string,[AnimeData](https://github.com/folklorecrysisprogrammer/folklorecrisis/wiki/AnimeData)>_|new Dictionary<string,[AnimeData](https://github.com/folklorecrysisprogrammer/folklorecrisis/wiki/AnimeData)>()|[AnimeData](https://github.com/folklorecrysisprogrammer/folklorecrisis/wiki/AnimeData)のリスト。|
|**index**|_private int_|0|リストの読み込み位置。|
|**nowAnimeData**|_private [AnimeData](https://github.com/folklorecrysisprogrammer/folklorecrisis/wiki/AnimeData)_||現在再生中のアニメーション。|
|**speed**|_private uint_|0|コマ送りの速さ（フレーム単位）|
|**StopFlag**|_private bool_|false|再生を止めるフラグ。|

## Propertys
|名前|属性|概要|
|:--|:--|:--|
|**Speed**|_public uint_|speedの値を取得、代入します。|
|**State**|_public int?_|nowAnimeDataの状態。|

## Functions
|名前|属性|概要|
|:--|:--|:--|
|**Update()**|_public override void_|遅延カウント。|
|**AddTexture(string animeKey, ITexture[] textureList, AnimeTrigger[] triggers = null, int? defaultState = null)**|_public void_|アニメーション画像追加。|
|**leUpdate()**|_public override IEnumerator_|アニメーションする。|
|**Play()**|_public void_|再生します。|
|**Resume()**|_public void_|途中再開。|
|**SetAnime(string animekey)**|_public void_|アニメーション選択。|
|**Stop()**|_public void_|停止。|