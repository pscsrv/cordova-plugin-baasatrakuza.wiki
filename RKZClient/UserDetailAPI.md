# ユーザー詳細管理API

ユーザー詳細管理APIは以下のメソッドを提供します。

* [getUserDetailListメソッド](#getuserdetaillistメソッド)
* [getPaginateUserDetailListメソッド](#getpaginateuserdetaillistメソッド)
* [getUserDetailメソッド](#getuserdetailメソッド)
* [addUserDetailメソッド](#adduserdetailメソッド)
* [editUserDetailメソッド](#edituserdetailメソッド)
* [deleteUserDetailメソッド](#deleteuserdetailメソッド)
* [deleteAllUserDetailメソッド](#deletealluserdetailメソッド)
* [getSharedUserDetailListメソッド](#getshareduserdetaillistメソッド)
* [getPaginateSharedUserDetailListメソッド](#getpaginateshareduserdetaillistメソッド)
* [getSharedUserDetailメソッド](#getshareduserdetailメソッド)

## getUserDetailListメソッド

BaaS@rakuzaに設定されているユーザー詳細を、リストで複数件取得します。

検索条件およびソート条件を指定して取得することも可能です。

```js
RKZClient.getUserDetailList(objectId, userAccessToken, searchConditions, sortConditions, extensionAttributes, success, error);
```

* **objectId**: `String` オブジェクトID (必須)

* **userAccessToken**: `String` ユーザーアクセストークン (必須)

* **searchConditions**: `Array` [[RKZSearchConditionオブジェクト|RKZSearchCondition]]の配列

    検索条件を指定します。

* **sortConditions**: `Array` [[RKZSortConditionオブジェクト|RKZSortCondition]]の配列

    ソート条件を指定します。

* **extensionAttributes**:`Object`　ユーザー詳細取得時の拡張パラメータが指定できます。(任意)

    お気に入りとして登録された内容を取得する場合は、以下のパラメータを指定します。

    ```js
    {
        user_access_token: "user_access_tokenXXX",
        show_favorite: ture,
        show_favorite_summary: ture
    }
    ```
    - **user_access_token**: `String` ユーザーアクセストークン

    - **show_favorite**: `Boolean`

        お気に入りとして登録しているかの状況を取得する場合`true`を設定します。

    - **show_favorite_summary**: `Boolean`

        ユーザー詳細をお気に入りとして登録したユーザーの件数を取得する場合`true`を設定します。

    :information_source: ユーザー詳細のお気に入りを管理するには、[お気に入り管理API](FavoriteAPI)を参照してください。

* **success**: `function` 成功時コールバック関数

    ```js
    function(datas) {
        // 成功時の処理
    }
    ```

    - **datas**: `Array` [ユーザー詳細情報オブジェクト](Objects#ユーザー詳細情報オブジェクト)の配列

* **error**: `function` [失敗時のコールバック関数](ErrorCallback)

## getPaginateUserDetailListメソッド

BaaS@rakuzaに設定されているユーザー詳細を、取得する件数 (limit) と取得する開始位置 (offset) を指定して、リストの形式で複数件数取得します。

検索条件およびソート条件を指定して、絞り込んだ結果にlimitとoffsetを指定することも可能です。

```js
RKZClient.getPaginateUserDetailList(objectId, userAccessToken, limit, offset, searchConditions, sortConditions, extensionAttributes, success, error);
```

* **objectId**: `String` オブジェクトID (必須)

* **userAccessToken**: `String` ユーザーアクセストークン (必須)

* **limit**: `Number` 取得する件数 (必須)

* **offset**: `Number` 取得するデータの開始位置 (必須)

    0〜の開始位置 (レコード位置) を指定します。

* **searchConditions**: `Array` [[RKZSearchConditionオブジェクト|RKZSearchCondition]]の配列

    検索条件を指定します。

* **sortConditions**: `Array` [[RKZSortConditionオブジェクト|RKZSortCondition]]の配列

    ソート条件を指定します。

* **extensionAttributes**:`Object`　ユーザー詳細取得時の拡張パラメータが指定できます。(任意)

    お気に入りとして登録された内容を取得する場合は、以下のパラメータを指定します。

    ```js
    {
        user_access_token: "user_access_tokenXXX",
        show_favorite: ture,
        show_favorite_summary: ture
    }
    ```
    - **user_access_token**: `String` ユーザーアクセストークン

    - **show_favorite**: `Boolean`

        お気に入りとして登録しているかの状況を取得する場合`true`を設定します。

    - **show_favorite_summary**: `Boolean`

        ユーザー詳細をお気に入りとして登録したユーザーの件数を取得する場合`true`を設定します。

    :information_source: ユーザー詳細のお気に入りを管理するには、[お気に入り管理API](FavoriteAPI)を参照してください。

* **success**: `function` 成功時コールバック関数

    ```js
    function(data) {
        // 成功時の処理
    }
    ```

    - **data**: `Object` [ページング情報オブジェクト](Objects#ページング情報オブジェクト)

* **error**: `function` [失敗時のコールバック関数](ErrorCallback)

## getUserDetailメソッド

BaaS@rakuzaに設定されているユーザー詳細を、ユーザー詳細IDを指定して一件取得します。

```js
RKZClient.getUserDetail(objectId, userAccessToken, userDetailId, extensionAttributes, success, error);
```

* **objectId**: `String` オブジェクトID (必須)

* **userAccessToken**: `String` ユーザーアクセストークン (必須)

* **userDetailId**: `String` ユーザー詳細ID (必須)

* **extensionAttributes**:`Object`　ユーザー詳細取得時の拡張パラメータが指定できます。(任意)

    お気に入りとして登録された内容を取得する場合は、以下のパラメータを指定します。

    ```js
    {
        user_access_token: "user_access_tokenXXX",
        show_favorite: ture,
        show_favorite_summary: ture
    }
    ```
    - **user_access_token**: `String` ユーザーアクセストークン

    - **show_favorite**: `Boolean`

        お気に入りとして登録しているかの状況を取得する場合`true`を設定します。

    - **show_favorite_summary**: `Boolean`

        ユーザー詳細をお気に入りとして登録したユーザーの件数を取得する場合`true`を設定します。

    :information_source: ユーザー詳細のお気に入りを管理するには、[お気に入り管理API](FavoriteAPI)を参照してください。

* **success**: `function` 成功時コールバック関数

    ```js
    function(data) {
        // 成功時の処理
    }
    ```

    - **data**: `Object` [ユーザー詳細情報オブジェクト](Objects#ユーザー詳細情報オブジェクト)

* **error**: `function` [失敗時のコールバック関数](ErrorCallback)

## addUserDetailメソッド

BaaS@rakuzaに設定されているユーザー詳細にデータを追加します。

```js
RKZClient.addUserDetail(userDetail, userAccessToken, success, error);
```

* **userDetail**: `Object` [ユーザー詳細情報オブジェクト](Objects#ユーザー詳細情報オブジェクト) (必須)

* **userAccessToken**: `String` ユーザーアクセストークン (必須)

* **success**: `function` 成功時コールバック関数

    ```js
    function(data) {
        // 成功時の処理
    }
    ```

    - **data**: `Object` [ユーザー詳細情報オブジェクト](Objects#ユーザー詳細情報オブジェクト)

* **error**: `function` [失敗時のコールバック関数](ErrorCallback)

## editUserDetailメソッド

BaaS@rakuzaに設定されているユーザー詳細を、ユーザー詳細IDを指定して一件更新します。

```js
RKZClient.editUserDetail(userDetail, userAccessToken, success, error);
```

* **userDetail**: `Object` [ユーザー詳細情報オブジェクト](Objects#ユーザー詳細情報オブジェクト) (必須)

* **userAccessToken**: `String` ユーザーアクセストークン (必須)

* **success**: `function` 成功時コールバック関数

    ```js
    function(data) {
        // 成功時の処理
    }
    ```

    - **data**: `Object` [ユーザー詳細情報オブジェクト](Objects#ユーザー詳細情報オブジェクト)

* **error**: `function` [失敗時のコールバック関数](ErrorCallback)

## deleteUserDetailメソッド

BaaS@rakuzaに設定されているユーザー詳細を、検索条件を指定して削除します。

```js
RKZClient.deleteUserDetail(objectId, userAccessToken, searchConditions, success, error);
```

* **objectId**: `String` オブジェクトID (必須)

* **userAccessToken**: `String` ユーザーアクセストークン (必須)

* **searchConditions**: `Array` [RKZSearchConditionオブジェクト](RKZSearchCondition)の配列

    削除条件を指定します。

* **success**: `function` 成功時コールバック関数

    ```js
    function(deleteCount) {
        // 成功時の処理
    }
    ```

    - **deleteCount**: `Number` 削除データ件数

* **error**: `function` [失敗時のコールバック関数](ErrorCallback)

## deleteAllUserDetailメソッド

BaaS@rakuzaに設定されているユーザー詳細を、すべて削除します。

```js
RKZClient.deleteAllUserDetail(objectId, userAccessToken, success, error);
```

* **objectId**: `String` オブジェクトID (必須)

* **userAccessToken**: `String` ユーザーアクセストークン (必須)

* **success**: `function` 成功時コールバック関数

    ```js
    function(deleteCount) {
        // 成功時の処理
    }
    ```

  - **deleteCount**: `Number` 削除データ件数

* **error**: `function` [失敗時のコールバック関数](ErrorCallback)

## getSharedUserDetailListメソッド

公開されているユーザー詳細を、リストで複数件取得します。

検索条件およびソート条件を指定して取得することも可能です。

```js
RKZClient.getSharedUserDetailList(objectId, userAccessToken, visibility, searchConditions, sortConditions, success, error);
```

* **objectId**: `String` オブジェクトID (必須)

* **userAccessToken**: `String` ユーザーアクセストークン (必須)

* **visibility**: `Array` 取得対象の公開範囲の配列

* **searchConditions**: `Array` [[RKZSearchConditionオブジェクト|RKZSearchCondition]]の配列

    検索条件を指定します。

* **sortConditions**: `Array` [[RKZSortConditionオブジェクト|RKZSortCondition]]の配列

    ソート条件を指定します。

* **success**: `function` 成功時コールバック関数

    ```js
    function(datas) {
        // 成功時の処理
    }
    ```

    - **datas**: `Array` [ユーザー詳細情報オブジェクト](Objects#ユーザー詳細情報オブジェクト)の配列

* **error**: `function` [失敗時のコールバック関数](ErrorCallback)

## getPaginateSharedUserDetailListメソッド

公開されているユーザー詳細を、取得する件数 (limit) と取得する開始位置 (offset) を指定して、リストの形式で複数件数取得します。

検索条件およびソート条件を指定して、絞り込んだ結果にlimitとoffsetを指定することも可能です。

```js
RKZClient.getPaginateSharedUserDetailList(objectId, userAccessToken, limit, offset, visibility, searchConditions, sortConditions, success, error);
```

* **objectId**: `String` オブジェクトID (必須)

* **userAccessToken**: `String` ユーザーアクセストークン (必須)

* **limit**: `Number` 取得する件数 (必須)

* **offset**: `Number` 取得するデータの開始位置 (必須)

    0〜の開始位置 (レコード位置) を指定します。

* **visibility**: `Array` 取得対象の公開範囲の配列

* **searchConditions**: `Array` [[RKZSearchConditionオブジェクト|RKZSearchCondition]]の配列

    検索条件を指定します。

* **sortConditions**: `Array` [[RKZSortConditionオブジェクト|RKZSortCondition]]の配列

    ソート条件を指定します。

* **success**: `function` 成功時コールバック関数

    ```js
    function(data) {
        // 成功時の処理
    }
    ```

    - **data**: `Object` [ページング情報オブジェクト](Objects#ページング情報オブジェクト)

* **error**: `function` [失敗時のコールバック関数](ErrorCallback)

## getSharedUserDetailメソッド

公開されているユーザー詳細を、ユーザー詳細IDを指定して一件取得します。

```js
RKZClient.getSharedUserDetail(objectId, userAccessToken, userDetailId, visibility, success, error);
```

* **objectId**: `String` オブジェクトID (必須)

* **userAccessToken**: `String` ユーザーアクセストークン (必須)

* **userDetailId**: `String` ユーザー詳細ID (必須)

* **visibility**: `Array` 取得対象の公開範囲の配列

* **success**: `function` 成功時コールバック関数

    ```js
    function(data) {
        // 成功時の処理
    }
    ```

    - **data**: `Object` [ユーザー詳細情報オブジェクト](Objects#ユーザー詳細情報オブジェクト)

* **error**: `function` [失敗時のコールバック関数](ErrorCallback)
