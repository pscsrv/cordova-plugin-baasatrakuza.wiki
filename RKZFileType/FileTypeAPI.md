# ファイルタイプ指定API

ファイルタイプ指定APIは以下のメソッドを提供します。

* [pngメソッド](#pngメソッド)
* [jpgメソッド](#jpgメソッド)
* [nothing](#nothing)

## pngメソッド

png形式の画像情報を生成して復帰します。

```js
RKZFileType.png(fileName, base64string)
```

* **fileName**: `String` アップロードするファイルの名前
* **base64string**: `String` 画像ファイルのbase64形式の文字列

## jpgメソッド

jpg形式の画像情報を生成して復帰します。

```js
RKZFileType.jpg(fileName, base64string)
```

* **fileName**: `String` アップロードするファイルの名前
* **base64string**: `String` 画像ファイルのbase64形式の文字列

## nothing

既に登録されているファイルを削除する際に指定します。

```js
RKZFileType.nothing
```

