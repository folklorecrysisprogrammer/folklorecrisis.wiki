## Description
Update関数を実行、管理しているクラスです。

おもな継承先として、[GameObject](https://github.com/folklorecrysisprogrammer/folklorecrisis/wiki/GameObject)、[Component](https://github.com/folklorecrysisprogrammer/folklorecrisis/wiki/Component)があります。
***

### Variables
|名前|属性|初期値|概要|
|:--|:--|:--|:--|
|**ie**|_private IEnumerator_||Update関数をコレクションするための変数。|
|**wait**|_private int_|0|UpdateDo関数の待機時間を受け取る。|

### Functions
|名前|属性|概要|
|:--|:--|:--|
|**Update()**|_public virtual IEnumerator_|継承先のオブジェクトで毎フレーム行う処理がある場合、これをオーバーライドする。|
|**Coroutine()**|_public_|ieにUpdate関数を代入する関数。|
|**UpdateDo()**|_public void_|Update関数を実行する関数。|
|**IeUpdate()**|_public virtual IEnumerator_|途中中断可能なUpdate関数。|