# コンタクト管理API

コンタクト管理APIは以下のメソッドを提供します。

* [getContactListメソッド](#getcontactlistメソッド)
* [addContactメソッド](#addcontactメソッド)

## getContactListメソッド

ユーザーのコンタクト情報をリストで複数件取得します。

検索条件およびソート条件を指定して取得することも可能です。

```js
RKZClient.getContactList(userAccessToken, searchConditions, sortConditions, success, error);
```

* **userAccessToken**: `String` ユーザーアクセストークン (必須)

* **searchConditions**: `Array` [RKZSearchConditionオブジェクト](RKZSearchCondition)の配列

    検索条件を指定します。

* **sortConditions**: `Array` [RKZSortConditionオブジェクト](RKZSortCondition)の配列

    ソート条件を指定します。

* **success**: `function` 成功時コールバック関数

    ```js
    function(datas) {
        // 成功時の処理
    }
    ```

    - **datas**: `Array` [コンタクト情報オブジェクト](Objects#コンタクト情報オブジェクト)の配列

* **error**: `function` [失敗時のコールバック関数](ErrorCallback)

---
## addContactメソッド

ユーザーのコンタクト情報を追加します。

```js
RKZClient.addData(userAccessToken, data, success, error);
```

* **userAccessToken**: `String` ユーザーアクセストークン (必須)

* **data**: `Object` [コンタクト情報オブジェクト](Objects#コンタクト情報オブジェクト)

* **success**: `function` 成功時コールバック関数

    ```js
    function(statusCode) {
        // 成功時の処理
    }
    ```

    - **statusCode**: `String` 正常終了のステータスコード

* **error**: `function` [失敗時のコールバック関数](ErrorCallback)
