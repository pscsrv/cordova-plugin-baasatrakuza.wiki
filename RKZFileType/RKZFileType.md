# RKZFileTypeクラス

ユーザー情報、ユーザー詳細情報、データオブジェクトの画像フィールドに対して、画像ファイルを設定するオブジェクトです。

画像ファイルをアップロードする場合は、各オブジェクトにて定義したファイル項目に対して、RKZFileTypeオブジェクトを指定します。

```js
var dataObject = {
    "image_field" : RKZFileType.jpg("fileName", base64string)
};
```

RKZFileTypeクラスは以下のメソッドを提供します。

|API|概要|
|:-:|:-|
| [ファイルタイプ指定API](FileTypeAPI) |BaaS@rakuzaにファイルをアップロードする際にファイルのタイプを指定するメソッドを提供します。<br /><br /><p>[pngメソッド](FileTypeAPI#pngメソッド)<br />[jpgメソッド](FileTypeAPI#jpgメソッド)<br />[nothing](FileTypeAPI#nothing)</p>|
