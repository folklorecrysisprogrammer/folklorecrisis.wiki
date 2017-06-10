## Description

***

## Variables
|名前|属性|初期値|概要|
|:--|:--|:--|:--|
|**ResourceCoreList**|_private Dictionary<string, ResourceCoreT>_|new Dictionary<string, ResourceCoreT>()|ResourceCoreキャッシュList。|

## Functions
|名前|属性|概要|
|:--|:--|:--|
|**AddNewResourceCore(string key,ResourceCoreT resourceCore)**|_protected void_|新しいリソースコアを登録。|
|**GetResourceCore(string key)**|_protected ResourceCoreT_|リソースコアを返す。|
|**isKey(string key)**|_protected bool_|キーが存在するかcheck。|
|**NotUsingResourceDelete()**|_public void_|使用していないリソースを解放。|
|**AllResourceDelete()**|_public void_|全てのリソースを解放。|