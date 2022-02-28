# お気に入り管理API

お気に入り管理APIは以下のメソッドを提供します。

* [addObjectDataToFavoriteメソッド](#addobjectdatatofavoriteメソッド)
* [deleteObjectDataFromFavoriteメソッド](#deleteobjectdatafromfavoriteメソッド)
* [addNewsToFavoriteメソッド](#addnewstofavoriteメソッド)
* [deleteNewsFromFavoriteメソッド](#deletenewsfromfavoriteメソッド)
* [addUserDetailToFavoriteメソッド](#adduserdetailtofavoriteメソッド)
* [deleteUserDetailFromFavoriteメソッド](#deleteuserdetailfromfavoriteメソッド)

## addObjectDataToFavoriteメソッド

指定したオブジェクトデータをお気に入りとして登録します。

```js
RKZClient.addObjectDataToFavorite(objectData, userAccessToken, success, error);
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

:warning: v2.0.0 より、`addFavoriteToObjectData`メソッドは非推奨になりました。かわりに、`addObjectDataToFavorite`メソッドを使用してください。

## deleteObjectDataFromFavoriteメソッド

登録されているオブジェクトデータのお気に入り情報を削除します。

```js
RKZClient.deleteObjectDataFromFavorite(objectData, userAccessToken, success, error);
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

:warning: v2.0.0 より、`deleteFavoriteToObjectData`メソッドは非推奨になりました。かわりに、`deleteObjectDataFromFavorite`メソッドを使用してください。

## addNewsToFavoriteメソッド

指定したお知らせをお気に入りとして登録します。

```js
RKZClient.addNewsToFavorite(news, userAccessToken, success, error);
```

* **news**: `Object` [お知らせ情報オブジェクト](Objects#お知らせ情報オブジェクト)（必須）

* **userAccessToken**: `String` ユーザーアクセストークン (必須)

    お知らせのお気に入り情報を取得するユーザーのアクセストークンを指定します。

* **success**: `function` 成功時コールバック関数

    ```js
    function(statusCode) {
        // 成功時の処理
    }
    ```

    - **statusCode**: `String` 正常終了のステータスコード

* **error**: `function` [失敗時のコールバック関数](ErrorCallback)

## deleteNewsFromFavoriteメソッド

登録されているお知らせのお気に入り情報を削除します。

```js
RKZClient.deleteNewsFromFavorite(news, userAccessToken, success, error);
```

* **news**: `Object` [お知らせ情報オブジェクト](Objects#お知らせ情報オブジェクト)（必須）

* **userAccessToken**: `String` ユーザーアクセストークン (必須)

    お知らせのお気に入り情報を削除するユーザーのアクセストークンを指定します。

* **success**: `function` 成功時コールバック関数

    ```js
    function(statusCode) {
        // 成功時の処理
    }
    ```

    - **statusCode**: `String` 正常終了のステータスコード

* **error**: `function` [失敗時のコールバック関数](ErrorCallback)

## addUserDetailToFavoriteメソッド

指定したユーザー詳細をお気に入りとして登録します。

```js
RKZClient.addUserDetailToFavorite(userDetail, userAccessToken, success, error);
```

* **userDetail**: `Object` [ユーザー詳細情報オブジェクト](Objects#ユーザー詳細情報オブジェクト)（必須）

* **userAccessToken**: `String` ユーザーアクセストークン (必須)

    ユーザー詳細のお気に入り情報を取得するユーザーのアクセストークンを指定します。

* **success**: `function` 成功時コールバック関数

    ```js
    function(statusCode) {
        // 成功時の処理
    }
    ```

    - **statusCode**: `String` 正常終了のステータスコード

* **error**: `function` [失敗時のコールバック関数](ErrorCallback)

## deleteUserDetailFromFavoriteメソッド

登録されているユーザー詳細のお気に入り情報を削除します。

```js
RKZClient.deleteNewsFromFavorite(userDetail, userAccessToken, success, error);
```

* **userDetail**: `Object` [ユーザー詳細情報オブジェクト](Objects#ユーザー詳細情報オブジェクト)（必須）

* **userAccessToken**: `String` ユーザーアクセストークン (必須)

    ユーザー詳細のお気に入り情報を削除するユーザーのアクセストークンを指定します。

* **success**: `function` 成功時コールバック関数

    ```js
    function(statusCode) {
        // 成功時の処理
    }
    ```

    - **statusCode**: `String` 正常終了のステータスコード

* **error**: `function` [失敗時のコールバック関数](ErrorCallback)
