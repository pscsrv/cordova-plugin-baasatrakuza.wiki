# お気に入り管理API

お気に入り管理APIは以下のメソッドを提供します。

* [addFavoriteToObjectDataメソッド](#addfavoritetoobjectdataメソッド)
* [deleteFavoriteToObjectDataメソッド](#deletefavoritetoobjectdataメソッド)

:information_source: お気に入り登録をした結果を取得する場合は、[getDataListメソッド](DataAPI#getdatalistメソッド)、[getPaginateDataListメソッド](DataAPI#getpaginatedatalistメソッド)で取得することができます。

## addFavoriteToObjectDataメソッド

指定したオブジェクトデータをお気に入りとして登録します。

```js
RKZClient.addFavoriteToObjectData(objectData, userAccessToken, success, error);
```

* **objectData**: `Object` [オブジェクトデータ情報オブジェクト](Objects#オブジェクトデータ情報オブジェクト)（必須）

* **userAccessToken**: `String` ユーザーアクセストークン (必須)

    オブジェクトのお気に入り情報を取得するユーザーのアクセストークンを指定します。

* **success**: `function` 成功時コールバック関数

    ```js
    function(statusCode) {
        // 成功時の処理
    }
    ```

    - **statusCode**: `String` 正常終了のステータスコード

* **error**: `function` [失敗時のコールバック関数](ErrorCallback)

## deleteFavoriteToObjectDataメソッド

登録されているオブジェクトデータのお気に入り情報を削除します。

```js
RKZClient.deleteFavoriteToObjectData(objectData, userAccessToken, success, error);
```

* **objectData**: `Object` [オブジェクトデータ情報オブジェクト](Objects#オブジェクトデータ情報オブジェクト)（必須）

* **userAccessToken**: `String` ユーザーアクセストークン (必須)

    オブジェクトのお気に入り情報を削除するユーザーのアクセストークンを指定します。

* **success**: `function` 成功時コールバック関数

    ```js
    function(statusCode) {
        // 成功時の処理
    }
    ```

    - **statusCode**: `String` 正常終了のステータスコード

* **error**: `function` [失敗時のコールバック関数](ErrorCallback)
