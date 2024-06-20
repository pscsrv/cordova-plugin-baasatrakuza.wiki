
# プッシュ管理API

プッシュ管理APIは以下のメソッドを提供します。

* [registPushDeviceTokenメソッド](#registpushdevicetokenメソッド)

* [clearPushDeviceTokenメソッド](#clearpushdevicetokenメソッド)

* [openPushメソッド](#openPushメソッド)

## registPushDeviceTokenメソッド

プッシュデバイストークンを登録します。

```js
RKZClient.registPushDeviceToken(userAccessToken, deviceToken, success, error);
```

* **userAccessToken**: `String` ユーザーアクセストークン (必須)

* **deviceToken**: `String` デバイストークン (必須)

    プッシュ通知に使用するデバイストークンを指定します。

    :information_source: デバイストークンは別途プラグインを導入するなどで取得をお願いします。

* **success**: `function` 成功時コールバック関数

    ```js
    function(statusCode) {
        // 成功時の処理
    }
    ```

    - **statusCode**: `String` 正常終了のステータスコード

* **error**: `function` [失敗時のコールバック関数](ErrorCallback)

## clearPushDeviceTokenメソッド

プッシュデバイストークンを削除します。

```js
RKZClient.clearPushDeviceToken(userAccessToken, success, error);
```

* **userAccessToken**: `String` ユーザーアクセストークン （必須)

* **success**: `function` 成功時コールバック関数

    ```js
    function(statusCode) {
        // 成功時の処理
    }
    ```

    - **statusCode**: `String` 正常終了のステータスコード

* **error**: `function` [失敗時のコールバック関数](ErrorCallback)

## openPushメソッド

開封率を計測します。

```js
RKZClient.openPush(userAccessToken, pushNo, success, error);
```

* **userAccessToken**: `String` ユーザーアクセストークン （必須)

* **pushNo**: `Number` プッシュ番号 （必須)

* **success**: `function` 成功時コールバック関数

    ```js
    function(statusCode) {
        // 成功時の処理
    }
    ```

    - **statusCode**: `String` 正常終了のステータスコード

* **error**: `function` [失敗時のコールバック関数](ErrorCallback)
