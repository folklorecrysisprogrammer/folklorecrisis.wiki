## Description
アニメーションのデータを持ち、遷移を管理するクラス。

***

## Variables
|名前|属性|初期値|概要|
|:--|:--|:--|:--|
|**anime**|_readonly Anime_||アニメーションを切り替えさせるAnime。|
|**CurrentTrigger**|_AnimeTrigger_|null|現在遅延中のTrigger。|
|**defaultTrigger**|_readonly AnimeTrigger_|null||
|**lazyCounter**|_int_|0|Trigger遅延をカウントする用。|
|**state**|_int?_||現在の状態|
|**texes**|_public readonly ITexture[]_||アニメーションに使うテクスチャ。|
|**triggers**|_readonly AnimeTrigger[]_||遷移Triggerの配列。|

## Propertys
|名前|属性|概要|
|:--|:--|:--|
|**State**|_public int?_|stateを取得、代入します。|

## Functions
|名前|属性|概要|
|:--|:--|:--|
|**AnimeData(Anime anime,ITexture[] texes,AnimeTrigger[] triggers=null,int? defaultState = null)**|_public_||
|**LazyCount()**|_public void_|遅延カウント|
|**Reset()**|_public AnimeData_|再利用できるように初期化。|
|**StateCheck()**|_private void_|ステートが変更された時にTriggerの遷移条件と一致するかcheckします。|