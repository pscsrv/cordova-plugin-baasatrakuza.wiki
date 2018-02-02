# ポイント管理API

ポイント管理APIは以下のメソッドを提供します。

* [getPointメソッド](#getpointメソッド)
* [addPointメソッド](#addpointメソッド)

## getPointメソッド

ユーザーが保持しているポイント情報を取得します。

```js
RKZClient.getPoint(userAccessToken, success, error);
```

* **userAccessToken**: `String` ユーザーアクセストークン (必須)

* **success**: `function` 成功時コールバック関数

    ```js
    function(data) {
        // 成功時の処理
    }
    ```

    * **data**: `Object` ポイント情報オブジェクト

        ```js
        {
            point: 10
        }
        ```
        * **point** `Number` ポイント数

* **error**: `function` [失敗時のコールバック関数](ErrorCallback)

## addPointメソッド

ユーザーがへポイントの付与を行います。

```js
RKZClient.addPoint(userAccessToken, point, addDate, success, error);
```

* **userAccessToken**: `String` ユーザーアクセストークン (必須)

* **point**: `Number` ポイント (必須)

    加算するポイントを指定します。

    負の値を指定することでポイントの減算も行えます。

* **addDate**: `Date` ポイント追加日 (必須)

* **success**: `function` 成功時コールバック関数

    ```js
    function(data) {
        // 成功時の処理
    }
    ```

    * **data**: `Object` ポイント情報オブジェクト

        加算・減算後の最新ポイント情報が返却されます。

        ```js
        {
            point: 10
        }
        ```
        * **point** `Number` ポイント数

* **error**: `function` [失敗時のコールバック関数](ErrorCallback)
