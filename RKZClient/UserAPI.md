# ユーザー管理API

ユーザー管理APIは以下のメソッドを提供します。

* [registUserメソッド](#registuserメソッド)
* [getUserメソッド](#getuserメソッド)
* [editUserメソッド](#edituserメソッド)
* [editPasswordメソッド](#editpasswordメソッド)
* [deleteUserメソッド](#deleteUserメソッド)
* [registModelChangeCodeメソッド](#registmodelchangecodeメソッド)
* [authModelChangeメソッド](#authmodelchangeメソッド)
* [userAuthメソッド](#userauthメソッド)
* [updateUserAccessTokenメソッド](#updateuseraccesstokenメソッド)
* [beginUpdateUserAccessTokenメソッド](#beginupdateuseraccesstokenメソッド)
* [commitUpdateUserAccessTokenメソッド](#commitupdateuseraccesstokenメソッド)
* [getUserFieldDataListメソッド](#getuserfielddatalistメソッド)

## registUserメソッド

ユーザー情報を登録します。

登録に成功すると各種APIの認証で使用するユーザーアクセストークンが発行されます。

:warning: ユーザーアクセストークンはアプリ側で恒久的に保存するようにしてください。

```js
RKZClient.registUser(data, success, error);
```

* **data**: `Object` [ユーザー情報オブジェクト](Objects#ユーザー情報オブジェクト)

    登録内容を設定したユーザー情報オブジェクトを指定します。

* **success**: `function` 成功時コールバック関数

    ```js
    function(data) {
        // 成功時の処理
    }
    ```

    - **data**: `Object` [ユーザー情報オブジェクト](Objects#ユーザー情報オブジェクト)

        登録後の最新ユーザー情報オブジェクトが返却されます。

        :information_source: 発行されたユーザーアクセストークンが設定されています。

* **error**: `function` [失敗時のコールバック関数](ErrorCallback)

## getUserメソッド

ユーザー情報を取得します。

```js
RKZClient.editUser(userAccessToken, success, error);
```

* **userAccessToken**: `String` ユーザーアクセストークン （必須)

* **success**: `function` 成功時コールバック関数

    ```js
    function(data) {
        // 成功時の処理
    }
    ```

    - **data**: `Object` [ユーザー情報オブジェクト](Objects#ユーザー情報オブジェクト)

        ユーザー情報が返却されます。

* **error**: `function` [失敗時のコールバック関数](ErrorCallback)

## editUserメソッド

ユーザー情報を編集します。

```js
RKZClient.editUser(data, success, error);
```

* **data**: `Object` [ユーザー情報オブジェクト](Objects#ユーザー情報オブジェクト)

    編集内容を設定したユーザー情報オブジェクトを指定します。

    :warning: 指定するユーザー情報オブジェクトには必ずユーザーアクセストークンを設定してください。

* **success**: `function` 成功時コールバック関数

    ```js
    function(data) {
        // 成功時の処理
    }
    ```

    - **data**: `Object` [ユーザー情報オブジェクト](Objects#ユーザー情報オブジェクト)

        編集後の最新ユーザー情報が返却されます。

* **error**: `function` [失敗時のコールバック関数](ErrorCallback)

## editPasswordメソッド

パスワードを変更します。

```js
RKZClient.editPassword(userAccessToken, nowPassword, newPassword, success, error);
```

* **userAccessToken**: `String` ユーザーアクセストークン （必須)

* **nowPassword**: `String` 変更前パスワード （必須)

* **newPassword**: `String` 変更後パスワード （必須)

* **success**: `function` 成功時コールバック関数

    ```js
    function(statusCode) {
        // 成功時の処理
    }
    ```

    - **statusCode**: `String` 正常終了のステータスコード

* **error**: `function` [失敗時のコールバック関数](ErrorCallback)

## deleteUserメソッド

ユーザー情報を削除します。

```js
RKZClient.deleteUser(userAccessToken, success, error);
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


## registModelChangeCodeメソッド

機種変更登録情報を指定して、機種変更認証コードの発行を行います。

```js
RKZClient.registModelChangeCode(userAccessToken, params, success, error);
```

* **userAccessToken**: `String` ユーザーアクセストークン （必須)

* **params**: `Object` 機種変更登録情報オブジェクト

    機種変更の登録情報を設定します。

    ```js
    {
        password: "password",
        limit_code: 10,
        limit_minute: 1440
    }
    ```
    - **password** `String` 認証パスワード

        機種変更認証パスワードを指定します。

        任意のパスワードが設定できます。

        :information_source: 未設定の場合、機種変更認証時に機種変更認証パスワードが不要になります。

    - **limit_code** `Number` 認証コード桁数

        発行する機種変更認証コードの桁数を指定します。

        :information_source: 未設定の場合、システム規定の桁数(5桁)で発行されます。

    - **limit_minute** `Number` 認証コード有効時間(分)

        発行する機種変更認証コードの有効時間を分で指定します。

        :information_source: 未設定の場合、有効時間は1440分(24時間)で発行されます。

* **userAccessToken**: `String` ユーザーアクセストークン (必須)

* **success**: `function` 成功時コールバック関数

    ```js
    function(data) {
        // 成功時の処理
    }
    ```

    - **data**: `Object` 機種変更認証情報オブジェクト

        機種変更の認証情報が返却されます。

        ```js
        {
            model_change_code: "abcde",
            limit_date: "2017-01-23 22:59:21+0900"
        }
        ```

        - **model_change_code** `String` 機種変更認証コード

            発行された機種変更認証コードが設定されています。

        - **limit_date** `Date` 認証認証コード有効期限

            発行された機種変更認証コードの有効期限が設定されています。

* **error**: `function` [失敗時のコールバック関数](ErrorCallback)

## authModelChangeメソッド

機種変更認証コードの認証を行います。

:warning: 認証が成功するとユーザーアクセストークンが新しく発行され、古いユーザーアクセストークンは使用できなくなります。

```js
RKZClient.authModelChange(modelChangeCode, password, success, error);
```

* **modelChangeCode**: `String` 機種変更認証コード （必須)

* **password**: `String` 機種変更認証パスワード

* **success**: `function` 成功時コールバック関数

    ```js
    function(data) {
        // 成功時の処理
    }
    ```

    - **data**: `Object` [ユーザー情報オブジェクト](Objects#ユーザー情報オブジェクト)

        認証されたユーザー情報オブジェクトが返却されます。

        :information_source: 新しく発行されたユーザーアクセストークンが設定されています。

* **error**: `function` [失敗時のコールバック関数](ErrorCallback)

## userAuthメソッド

ログイン情報でのユーザー認証を行います。

```js
RKZClient.userAuth(loginId, password, success, error);
```

* **loginId**: `String` ログインID （必須)

* **password**: `String` パスワード （必須)

* **success**: `function` 成功時コールバック関数

    ```js
    function(data) {
        // 成功時の処理
    }
    ```

    - **data**: `Object` [ユーザー情報オブジェクト](Objects#ユーザー情報オブジェクト)

        認証されたユーザー情報オブジェクトが返却されます。

* **error**: `function` [失敗時のコールバック関数](ErrorCallback)

## updateUserAccessTokenメソッド

ユーザーアクセストークンを更新します。

:warning: 更新が成功するとユーザーアクセストークンが新しく発行され、古いユーザーアクセストークンは使用できなくなります。

```js
RKZClient.updateUserAccessToken(userAccessToken, success, error);
```

* **userAccessToken**: `String` ユーザーアクセストークン （必須)

* **success**: `function` 成功時コールバック関数

    ```js
    function(newUserAccessToken) {
        // 成功時の処理
    }
    ```

    - **newUserAccessToken**: `String` 新しいユーザーアクセストークン

        新しく発行されたユーザーアクセストークンが返却されます。

* **error**: `function` [失敗時のコールバック関数](ErrorCallback)

## beginUpdateUserAccessTokenメソッド

新しいユーザーアクセストークンを仮発行します。

:warning: 更新が成功するとユーザーアクセストークンが新しく発行されますが、 [commitUpdateUserAccessTokenメソッド](#commitupdateuseraccesstokenメソッド) を呼び出すまで、新しいユーザーアクセストークンは使用できません。

```js
RKZClient.beginUpdateUserAccessToken(userAccessToken, success, error);
```

* **userAccessToken**: `String` ユーザーアクセストークン （必須)

* **success**: `function` 成功時コールバック関数

    ```js
    function(newUserAccessToken) {
        // 成功時の処理
    }
    ```

    - **newUserAccessToken**: `String` 新しいユーザーアクセストークン

        新しく発行されたユーザーアクセストークンが返却されます。

* **error**: `function` [失敗時のコールバック関数](ErrorCallback)

## commitUpdateUserAccessTokenメソッド

新しいユーザーアクセストークンを確定します。

:warning: 更新が成功するとユーザーアクセストークンが新しく発行され、古いユーザーアクセストークンは使用できなくなります。

```js
RKZClient.commitUpdateUserAccessToken(userAccessToken, success, error);
```

* **userAccessToken**: `String` 古いユーザーアクセストークン （必須)

* **success**: `function` 成功時コールバック関数

    ```js
    function(newUserAccessToken) {
        // 成功時の処理
    }
    ```

    - **newUserAccessToken**: `String` 新しいユーザーアクセストークン

        新しく発行されたユーザーアクセストークンが返却されます。

* **error**: `function` [失敗時のコールバック関数](ErrorCallback)

## getUserFieldDataListメソッド

BaaS@rakuzaに設定されているオブジェクトのフィールド定義情報を、リストで取得します。

```js
RKZClient.getUserFieldDataList(visibleFieldOnly, success, error);
```

* **visibleFieldOnly**: `Boolean` 表示項目のみ対象 (任意)。 true:表示項目のみ, false:表示項目以外も対象

* **success**: `function` 成功時コールバック関数

    ```js
    function(fields) {
        // 成功時の処理
    }
    ```

    - **fields**: `Object` [フィールド情報オブジェクト](Objects#フィールド情報オブジェクト)

* **error**: `function` [失敗時のコールバック関数](ErrorCallback)
