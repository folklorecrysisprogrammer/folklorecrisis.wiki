## Description
アニメーションが遷移する状態を定義する。

***

## Variables
|名前|属性|初期値|概要|
|:--|:--|:--|:--|
|**animeKey**|_public readonly string_||遷移するアニメキー名を指定。|
|**inovokeState**|_public readonly int_||遷移条件。|
|**lazyTime**|_readonly int_||遷移の遅延（フレーム単位）|

## Functions
|名前|属性|概要|
|:--|:--|:--|
|**AnimeTrigger(int invokeState,string animeKey,int lazyTime=0)**|_public_||