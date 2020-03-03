# v1.2.2

#### オブジェクトデータの画像ファイルを管理する項目にアップロードしたファイルを、削除することができるようになりました。

[FileType.nothing](FileTypeAPI#nothing) をオブジェクトデータの画像フィールドに指定すると、既にアップロードしているファイルを削除できるようになりました。

```js
objectData.attributes["image_field"] = RKZFileType.nothing;
```

# v1.2.1

#### setDefaultTimeoutを使用しない場合のデフォルトタイムアウト時間を修正しました。

[setDefaultTimeoutメソッド](SystemAPI#setdefaulttimeoutメソッド) のデフォルトタイムアウト値をv1.2.0より前のバージョンと同じ値に変更しました。

# v1.2.0

#### Version 1.2.0 より、リリースノートが追加されました。

#### オブジェクトデータをお気に入りに登録する機能が追加されました。

[お気に入り管理API](FavoriteAPI) を使って、オブジェクトデータをお気に入りに登録することが出来るようになりました。

#### お知らせの既読情報の登録方法に新しいAPIが追加されました。

[readNewsメソッド](NewsAPI#readnewsメソッド) で既読として登録することが出来るようになりました。  
[readNewsメソッド](NewsAPI#readnewsメソッド) にて既読の登録を行うと、管理者画面のお知らせ一覧で既読件数を管理することが出来るようになります。  
v1.2.0より、非推奨となるメソッドがあります。詳しくは[お知らせ管理API](NewsAPI)を確認してください。

#### プッシュデバイストークンをクリアするAPIが追加されました。

[clearPushDeviceTokenメソッド](PushAPI#clearpushdevicetokenメソッド) で登録されたプッシュデバイストークンをクリアすることが出来るようになりました。

#### API呼び出し時のタイムアウト時間を設定するAPIが追加されました。

[setDefaultTimeoutメソッド](SystemAPI#setdefaulttimeoutメソッド) で全てのAPIのタイムアウト時間を設定することが出来るようになりました。



