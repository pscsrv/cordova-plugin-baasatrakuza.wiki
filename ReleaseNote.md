## v1.5.1
### 変更
- システムメンテナンスやシステム障害発生時のエラーを他のエラーと区別できるようになりました。

### 修正
- [getFieldDataListメソッド](DataAPI#getfielddatalistメソッド)、[getUserFieldDataListメソッド](UserAPI#getuserfielddatalistメソッド)、[getReleasedSegmentNewsListメソッド](NewsAPI#getreleasedsegmentnewslistメソッド)で引数を省略した場合にコールバック関数が正しく呼び出されないバグを修正しました。
- [setTenantKeyメソッド](SystemAPI#settenantkeyメソッド)の呼び出しを最適化しました。(Androidのみ)

## v1.5.0

### 変更

- [addPointメソッド](PointAPI#addpointメソッド)に渡すポイント追加日を任意に変更しました。

### 修正

- [RKZSearchCondition.likeOr](SearchAPI#likeorメソッド)の条件値に`Array`型以外を渡しても、失敗時のコールバックが呼び出されないバグに対応しました。
- [addContactメソッド](ContactAPI#addcontactメソッド)に渡す`data.point`に`-1`を指定した場合、バリデーションエラーになるバグに対応しました。(iOSのみ)
- [editUserメソッド](UserAPI#edituserメソッド)の成功時に返ってくるユーザー情報の日付項目（`birth_day`、`join_dte`）が正しく処理されていないバグに対応しました。
- [getDataWithRelationObjectsメソッド](DataAPI#getdatawithrelationobjectsメソッド)のデータ件数が0件の場合、エラーにならないバグに対応しました。(Androidのみ)
- [addPointメソッド](PointAPI#addpointメソッド)に渡すポイント追加日が登録されないバグに対応しました。(Androidのみ)
- お知らせ既読・未読で絞り込む検索条件の不具合に対応しました。
- 大量のデータを取得する際に一部のケースでパフォーマンスが極端に悪化する不具合に対応しました。(Androidのみ)

## v1.4.0

### オブジェクト項目に設定したQRコードの値からオブジェクトデータを取得するAPIが追加されました。

管理者機能にオブジェクトデータのレコード単位にユニークなQRコードを生成する機能が追加されました。  
追加されたAPIを利用すると、作成されたQRコードの値から該当するオブジェクトデータのレコードを取得することが出来ます。




## v1.3.0

#### WKWebViewに対応しました。(iOSのみ)

UIWebViewを利用している場合、以下の日程でApp Storeでアプリ申請を受け付けてくれなくなります。

* 新規リリース　→**2020/04**
* アップデート　→**2020/12**

参考サイト：  

* [https://developer.apple.com/news/?id=12232019b](https://developer.apple.com/news/?id=12232019b)
* [2020年4月以降のiOSアプリ申請について](https://qiita.com/keeey/items/d591aa212992b3281458#wkwebview-%E5%AF%BE%E5%BF%9C)

Ver1.3.0にて、`UIWebView` の利用を廃止し、 `WKWebView`に対応しました。  
BaaS@rakuzaにて、iOSアプリケーションを作成する場合は、Ver1.3.0を利用して下さい。  
また、既に公開されているアプリケーションの場合は、 [CordovaのUIWebView→WKWebView移行についてまとめ](https://qiita.com/kishisuke/items/d201790aeae2129ff2e3) を参考にして、Ver1.3.0への差し替えをお願いします。

## v1.2.2

#### オブジェクトデータの画像ファイルを管理する項目にアップロードしたファイルを、削除することができるようになりました。

[FileType.nothing](FileTypeAPI#nothing) をオブジェクトデータの画像フィールドに指定すると、既にアップロードしているファイルを削除できるようになりました。

```js
objectData.attributes["image_field"] = RKZFileType.nothing;
```

## v1.2.1

#### setDefaultTimeoutを使用しない場合のデフォルトタイムアウト時間を修正しました。

[setDefaultTimeoutメソッド](SystemAPI#setdefaulttimeoutメソッド) のデフォルトタイムアウト値をv1.2.0より前のバージョンと同じ値に変更しました。

## v1.2.0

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



