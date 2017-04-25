## Description
画像のメモリを管理するクラスです。

***

## Variables
|名前|属性|初期値|概要|
|:--|:--|:--|:--|
|**textureList**|_static public Dictionary<string, [TextureCore](https://github.com/folklorecrysisprogrammer/folklorecrisis/wiki/TextureCore)>_|new Dictionary<string, [TextureCore](https://github.com/folklorecrysisprogrammer/folklorecrisis/wiki/TextureCore)>()|画像キャッシュデータ。|
|**textureAtlasList**|_static public List<[TextureCore](https://github.com/folklorecrysisprogrammer/folklorecrisis/wiki/TextureCore)>_|new List<[TextureCore](https://github.com/folklorecrysisprogrammer/folklorecrisis/wiki/TextureCore)>()|分割画像キャッシュデータ。|

## Functions
|名前|属性|概要|
|:--|:--|:--|
|**GetTexture(string filePath)**|_static public [Texture](https://github.com/folklorecrysisprogrammer/folklorecrisis/wiki/Texture)_|[Texture](https://github.com/folklorecrysisprogrammer/folklorecrisis/wiki/Texture)を返します。|
|**GetTextureAtlas(string filePath ,int AllNum,int XNum, int YNum,int XSize, int YSize)**|_static public [Texture](https://github.com/folklorecrysisprogrammer/folklorecrisis/wiki/Texture)[]_|画像を分割して、[Texture](https://github.com/folklorecrysisprogrammer/folklorecrisis/wiki/Texture)配列を返します。|
|**NotUsingTextureDelete()**|_static public void_|使用していない画像を解放します。|
|**AllTextureDelete()**|_static public void_|全ての画像を解放します。|