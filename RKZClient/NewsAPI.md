# お知らせ管理API

お知らせ管理APIは以下のメソッドを提供します。

* [getNewsListメソッド](#getnewslistメソッド)
* [getSegmentNewsListメソッド](#getsegmentnewslistメソッド)
* [getReleasedNewsListメソッド](#getreleasednewslistメソッド)
* [getReleasedSegmentNewsListメソッド](#getreleasedsegmentnewslistメソッド)
* [getNewsメソッド](#getnewsメソッド)
* [getNewsReadHistoryListメソッド](#getnewsreadhistorylistメソッド)
* [getNewsReadHistoryメソッド](#getnewsreadhistoryメソッド)
* [registNewsReadHistoryメソッド](#registnewsreadhistoryメソッド)
* [readNewsメソッド](#readnewsメソッド)

## getNewsListメソッド

全てのお知らせ情報を、リストで複数件取得します。

検索条件およびソート条件を指定して取得することも可能です。

```js
RKZClient.getNewsList(limit, searchConditions, sortConditions, extensionAttrribute, success, error);
```

* **limit**: `Number` 取得件数

    取得件数の上限値を指定します。

    nullを指定すると、全件数取得します。

* **searchConditions**: `Array` [RKZSearchConditionオブジェクト](RKZSearchCondition)の配列

    検索条件を指定します。

* **sortConditions**: `Array` [RKZSortConditionオブジェクト](RKZSortCondition)の配列

    ソート条件を指定します。

* **extensionAttrribute**:`Object`　お知らせ取得時の拡張パラメータが指定できます。(任意。パラメータ省略可能)

    お知らせの未読・既読を取得する場合は以下のパラメータが指定できます。  

    ```js
    {
        user_access_token: "user_access_tokenXXX",
    }
    ```
    - **user_access_token**: `String` ユーザーアクセストークン。

* **success**: `function` 成功時コールバック関数

    ```js
    function(datas) {
        // 成功時の処理
    }
    ```

    - **datas**: `Array` [お知らせ情報オブジェクト](Objects#お知らせ情報オブジェクト)の配列

* **error**: `function` [失敗時のコールバック関数](ErrorCallback)

## getSegmentNewsListメソッド

セグメント(条件絞り込み)配信されたお知らせ情報を、リストで複数件取得します。

検索条件およびソート条件を指定して取得することも可能です。

```js
RKZClient.getSegmentNewsList(limit, userAccessToken, onlyMatchSegment, searchConditions, sortConditions, extensionAttribute, success, error);
```

* **limit**: `Number` 取得件数

    取得件数の上限値を指定します。

    nullを指定すると、全件数取得します。

* **userAccessToken**: `String` ユーザーアクセストークン (必須)

    セグメント配信を取得するユーザーのアクセストークンを指定します。

* **onlyMatchSegment**: `Boolean` セグメント配信のみ取得有無 (必須)

    <dl>
      <dt>true</dt>
      <dd>セグメント配信のみ返却します。</dd>
      <dt>false</dt>
      <dd>全てのお知らせを返却します。</dd>
    </dl>

* **searchConditions**: `Array` [RKZSearchConditionオブジェクト](RKZSearchCondition)の配列

    検索条件を指定します。

* **sortConditions**: `Array` [RKZSortConditionオブジェクト](RKZSortCondition)の配列

    ソート条件を指定します。

* **extensionAttrribute**:`Object`　お知らせ取得時の拡張パラメータが指定できます。(任意。パラメータ省略可能)

    お知らせの未読・既読を取得する場合は以下のパラメータが指定できます。  

    ```js
    {
        user_access_token: "user_access_tokenXXX",
    }
    ```
    - **user_access_token**: `String` ユーザーアクセストークン。

* **success**: `function` 成功時コールバック関数

    ```js
    function(datas) {
        // 成功時の処理
    }
    ```

    - **datas**: `Array` [お知らせ情報オブジェクト](Objects#お知らせ情報オブジェクト)の配列

* **error**: `function` [失敗時のコールバック関数](ErrorCallback)

## getReleasedNewsListメソッド

公開中のお知らせ情報のみを、リストで複数件取得します。

検索条件およびソート条件を指定して取得することも可能です。

```js
RKZClient.getReleasedNewsList(limit, searchConditions, sortConditions, extensionAttribute, success, error);
```

* **limit**: `Number` 取得件数

    取得件数の上限値を指定します。

    nullを指定すると、全件数取得します。

* **searchConditions**: `Array` [RKZSearchConditionオブジェクト](RKZSearchCondition)の配列

    検索条件を指定します。

* **sortConditions**: `Array` [RKZSortConditionオブジェクト](RKZSortCondition)の配列

    ソート条件を指定します。

* **extensionAttrribute**:`Object`　お知らせ取得時の拡張パラメータが指定できます。(任意。パラメータ省略可能)

    お知らせの未読・既読を取得する場合は以下のパラメータが指定できます。  

    ```js
    {
        user_access_token: "user_access_tokenXXX",
    }
    ```
    - **user_access_token**: `String` ユーザーアクセストークン。

* **success**: `function` 成功時コールバック関数

    ```js
    function(datas) {
        // 成功時の処理
    }
    ```

    - **datas**: `Array` [お知らせ情報オブジェクト](Objects#お知らせ情報オブジェクト)の配列

* **error**: `function` [失敗時のコールバック関数](ErrorCallback)

## getReleasedSegmentNewsListメソッド

セグメント(条件絞り込み)配信された公開中のお知らせ情報を、リストで複数件取得します。

検索条件およびソート条件を指定して取得することも可能です。

```js
RKZClient.getReleasedSegmentNewsList(limit, userAccessToken, onlyMatchSegment, searchConditions, sortConditions, extensionAttribute, success, error);
```

* **limit**: `Number` 取得件数

    取得件数の上限値を指定します。

    nullを指定すると、全件数取得します。

* **userAccessToken**: `String` ユーザーアクセストークン (必須)

    セグメント配信を取得するユーザーのアクセストークンを指定します。

* **onlyMatchSegment**: `Boolean` セグメント配信のみ取得有無 (必須)

    <dl>
      <dt>true</dt>
      <dd>セグメント配信のみ返却します。</dd>
      <dt>false</dt>
      <dd>全てのお知らせを返却します。</dd>
    </dl>

* **searchConditions**: `Array` [RKZSearchConditionオブジェクト](RKZSearchCondition)の配列

    検索条件を指定します。

* **sortConditions**: `Array` [RKZSortConditionオブジェクト](RKZSortCondition)の配列

    ソート条件を指定します。

* **extensionAttrribute**:`Object`　お知らせ取得時の拡張パラメータが指定できます。(任意。パラメータ省略可能)

    お知らせの未読・既読を取得する場合は以下のパラメータが指定できます。  

    ```js
    {
        user_access_token: "user_access_tokenXXX",
    }
    ```
    - **user_access_token**: `String` ユーザーアクセストークン。

* **success**: `function` 成功時コールバック関数

    ```js
    function(datas) {
        // 成功時の処理
    }
    ```

    - **datas**: `Array` [お知らせ情報オブジェクト](Objects#お知らせ情報オブジェクト)の配列

* **error**: `function` [失敗時のコールバック関数](ErrorCallback)

## getNewsメソッド

お知らせ情報のキー情報を指定してお知らせ情報を一件取得します。

```js
RKZClient.getNews(params, success, error);
```

* **params**: `Object` お知らせキー情報オブジェクト

    ```js
    {
        news_id: "1",
        tenant_id: "99999"
    }
    ```

    - **news_id** `String` お知らせID (必須)

    - **tenant_id** `String` テナントID

* **success**: `function` 成功時コールバック関数

    ```js
    function(data) {
        // 成功時の処理
    }
    ```

    - **data**: `Object` [お知らせ情報オブジェクト](Objects#お知らせ情報オブジェクト)

* **error**: `function` [失敗時のコールバック関数](ErrorCallback)

## getNewsReadHistoryListメソッド

ユーザーのお知らせ既読情報を全件取得します。

:warning:registNewsReadHistoryメソッドで登録したお知らせ既読情報のみ取得可能です。readNewsメソッドで登録したお知らせ既読情報は取得できません。

```js
RKZClient.getNewsReadHistoryList(userAccessToken, success, error);
```

* **userAccessToken**: `String` ユーザーアクセストークン (必須)

* **success**: `function` 成功時コールバック関数

    ```js
    function(datas) {
        // 成功時の処理
    }
    ```

    - **datas**: `Array` [お知らせ既読情報オブジェクト](Objects#お知らせ既読情報オブジェクト)の配列

* **error**: `function` [失敗時のコールバック関数](ErrorCallback)

## getNewsReadHistoryメソッド

お知らせ情報のキー情報を指定して、ユーザーのお知らせ既読情報を一件取得します。

:warning:registNewsReadHistoryメソッドで登録したお知らせ既読情報のみ取得可能です。readNewsメソッドで登録したお知らせ既読情報は取得できません。

```js
RKZClient.getNewsReadHistory(params, userAccessToken, success, error);
```

* **params**: `Object` お知らせキー情報オブジェクト

    ```js
    {
        news_id: "1",
        tenant_id: "99999"
    }
    ```

    - **news_id** `String` お知らせID (必須)

    - **tenant_id** `String` テナントID

* **userAccessToken**: `String` ユーザーアクセストークン (必須)

* **success**: `function` 成功時コールバック関数

    ```js
    function(data) {
        // 成功時の処理
    }
    ```

    - **data**: `Object` [お知らせ既読情報オブジェクト](Objects#お知らせ既読情報オブジェクト)

* **error**: `function` [失敗時のコールバック関数](ErrorCallback)

## registNewsReadHistoryメソッド

お知らせ既読情報の登録を行います。

:warning:本メソッドで登録したお知らせ既読情報は、getNewsReadHistoryメソッド、または、getNewsReadHistoryListメソッドで取得可能です。

```js
RKZClient.registNewsReadHistory(params, userAccessToken, success, error);
```

* **params**: `Object` お知らせ既読情報オブジェクト

    既読にする対象のお知らせ情報を設定します。

    ```js
    {
        news_id: "1",
        tenant_id: "",
        read_date: "2017-01-24 13:00:00+0900"
    }
    ```
    - **news_id** `String` お知らせID (必須)
    - **tenant_id** `String` テナントID
    - **read_date** `Date` 既読日時

* **userAccessToken**: `String` ユーザーアクセストークン (必須)

* **success**: `function` 成功時コールバック関数

    ```js
    function(statusCode) {
        // 成功時の処理
    }
    ```

    - **statusCode**: `String` 正常終了のステータスコード

* **error**: `function` [失敗時のコールバック関数](ErrorCallback)

## readNewsメソッド

お知らせ既読情報の登録を行います。

:warning:本メソッドで登録したお知らせ既読情報は、getNewsListメソッド、getSegmentNewsListメソッド、getReleasedNewsListメソッド、getReleasedSegmentNewsListで、extensionAttributeのパラメータを指定することで取得可能です。

```js
RKZClient.readNews(params, userAccessToken, success, error);
```

* **params**: `Object` お知らせ既読情報オブジェクト

    既読にする対象のお知らせ情報を設定します。

    ```js
    {
        news_id: "1",
    }
    ```
    - **news_id** `String` お知らせID (必須)

* **userAccessToken**: `String` ユーザーアクセストークン (必須)

* **success**: `function` 成功時コールバック関数

    ```js
    function(statusCode) {
        // 成功時の処理
    }
    ```

    - **statusCode**: `String` 正常終了のステータスコード

* **error**: `function` [失敗時のコールバック関数](ErrorCallback)
