# クーポン管理API

クーポン管理APIは以下のメソッドを提供します。

* [getCouponListメソッド](#getcouponlistメソッド)
* [getCouponメソッド](#getcouponメソッド)
* [exchangeCouponメソッド](#exchangecouponメソッド)
* [getMyCouponListメソッド](#getmycouponlistメソッド)
* [getMyCouponメソッド](#getmycouponメソッド)
* [useMyCouponメソッド](#usemycouponメソッド)

## getCouponListメソッド

全てのクーポン情報を、リストで複数件取得します。

検索条件およびソート条件を指定して取得することも可能です。

```js
RKZClient.getCouponList(searchConditions, sortConditions, success, error);
```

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

    - **datas**: `Array` [クーポン情報オブジェクト](Objects#クーポン情報オブジェクト)の配列

* **error**: `function` [失敗時のコールバック関数](ErrorCallback)

## getCouponメソッド

クーポンコードを指定してクーポン情報を一件取得します。

```js
RKZClient.getCoupon(couponCd, success, error);
```

* **couponCd**: `String` クーポンコード (必須)

* **success**: `function` 成功時コールバック関数

    ```js
    function(data) {
        // 成功時の処理
    }
    ```

    - **data**: `Object` [クーポン情報オブジェクト](Objects#クーポン情報オブジェクト)

* **error**: `function` [失敗時のコールバック関数](ErrorCallback)

## exchangeCouponメソッド

クーポンコードを指定してマイクーポンを発行します。

クーポン交換ポイントが設定されている場合は、ユーザーのポイントから自動的に減算されます。

```js
RKZClient.exchangeCoupon(userAccessToken, couponCd, quantity, success, error);
```

* **userAccessToken**: `String` ユーザーアクセストークン (必須)

* **couponCd**: `String` クーポンコード (必須)

* **quantity**: `Number` 数量 (必須)

* **success**: `function` 成功時コールバック関数

    ```js
    function(statusCode) {
        // 成功時の処理
    }
    ```

    - **statusCode**: `String` 正常終了のステータスコード

* **error**: `function` [失敗時のコールバック関数](ErrorCallback)

## getMyCouponListメソッド

ユーザーの全てのマイクーポン情報を、リストで複数件取得します。

検索条件およびソート条件を指定して取得することも可能です。

```js
RKZClient.getMyCouponList(userAccessToken, searchConditions, sortConditions, success, error);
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

    - **datas**: `Array` [マイクーポン情報オブジェクト](Objects#マイクーポン情報オブジェクト)の配列

* **error**: `function` [失敗時のコールバック関数](ErrorCallback)

## getMyCouponメソッド

マイクーポンコードを指定してマイクーポン情報を一件取得します。

```js
RKZClient.getMyCoupon(userAccessToken, couponCd, success, error);
```

* **userAccessToken**: `String` ユーザーアクセストークン (必須)

* **couponCd**: `String` マイクーポンコード (必須)

* **success**: `function` 成功時コールバック関数

    ```js
    function(data) {
        // 成功時の処理
    }
    ```

    - **data**: `Object` [マイクーポン情報オブジェクト](Objects#マイクーポン情報オブジェクト)

* **error**: `function` [失敗時のコールバック関数](ErrorCallback)

## useMyCouponメソッド

マイクーポン情報のキー情報を指定して、マイクーポン情報を使用済にします。

```js
RKZClient.useMyCoupon(userAccessToken, myCoupon, success, error);
```

* **userAccessToken**: `String` ユーザーアクセストークン (必須)

* **myCoupon**: `Object` マイクーポンコード (必須)

    ```js
    {
        code: "5",
        coupon_cd: "0001"
    }
    ```

    - **code** `String` マイクーポンコード (必須)

    - **coupon_cd** `String` クーポンコード (必須)

* **success**: `function` 成功時コールバック関数

    ```js
    function(statusCode) {
        // 成功時の処理
    }
    ```

    - **statusCode**: `String` 正常終了のステータスコード

* **error**: `function` [失敗時のコールバック関数](ErrorCallback)
