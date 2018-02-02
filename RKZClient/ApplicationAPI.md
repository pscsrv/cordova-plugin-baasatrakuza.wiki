# アプリケーション設定情報API

## getApplicationSettingDataメソッド

BaaS@rakuzaに設定したアプリケーション設定情報を取得します。

```js
RKZClient.getApplicationSettingData(success, error);
```

* **success**: `function` 成功時コールバック関数

    ```js
    function(data) {
        // 成功時の処理
    }
    ```

    * **data**: `Object` [アプリケーション設定情報オブジェクト](Objects#アプリケーション設定情報オブジェクト)

* **error**: `function` [失敗時のコールバック関数](ErrorCallback)
