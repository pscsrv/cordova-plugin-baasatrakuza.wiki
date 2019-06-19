# システムAPI

システムAPIは以下のメソッドを提供します。

* [setTenantKeyメソッド](#settenantkeyメソッド)
* [getSystemDateメソッド](#getsystemdateメソッド)
* [setDefaultTimeoutメソッド](#setdefaulttimeoutメソッド)

## setTenantKeyメソッド

テナント認証キーを設定してBaaS@rakuzaとの接続を行います。

RKZClientクラスの各APIメソッドを呼び出す前に、setTenantKeyメソッドを呼び出してSDKを利用可能な状態にします。

:warning: 本メソッドはCordovaの初期化が完了(devicereadyイベントが発火)した後に呼び出してください。
また、Onsen UIを利用している場合はOnsen UIコンポーネントの初期化が完了(ons.readyイベントが発火)した後に呼び出してください。

```js
RKZClient.setTenantKey(tenantKey, success, error);
```

* **tenantKey**: `String` テナント認証キー (必須)
* **success**: `function` 成功時コールバック関数

    ```js
    function() {
        // 成功時の処理
    }
    ```

* **error**: `function` [失敗時のコールバック関数](ErrorCallback)

## getSystemDateメソッド

BaaS@rakuzaのサーバー側システム日付を取得します。

:information_source: BaaS@rakuzaのタイムゾーンは JST です。

```js
RKZClient.getSystemDate(success, error);
```

* **success**: `function` 成功時コールバック関数

    ```js
    function(data) {
        // 成功時の処理
    }
    ```
    * **data**: `Date` システム日付

* **error**: `function` [[失敗時のコールバック関数|ErrorCallback]]

## setDefaultTimeoutメソッド

APIのタイムアウト時間を設定します。

:warning: デフォルトのタイムアウト時間はプラットフォームに依存します。

> :information_source: iOSでのデフォルトのタイムアウト時間は60秒です。  
> :information_source: Androidのデフォルトのタイムアウト時間は300秒です。

```js
RKZClient.setDefaultTimeout(timeout, success, error);
```
* **timeout**: `Number` タイムアウト時間 (単位：秒)

* **success**: `function` 成功時コールバック関数

    ```js
    function() {
        // 成功時の処理
    }
    ```

* **error**: `function` [[失敗時のコールバック関数|ErrorCallback]]




