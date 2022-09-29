# データ管理API

#### データ管理APIメソッドの一覧

* [getDataListメソッド](#getdatalistメソッド)
* [getPaginateDataListメソッド](#getpaginatedatalistメソッド)
* [getDataメソッド](#getdataメソッド)
* [addDataメソッド](#adddataメソッド)
* [editDataメソッド](#editdataメソッド)
* [deleteDataメソッド](#deletedataメソッド)
* [deleteAllDataメソッド](#deletealldataメソッド)
* [getDataWithRelationObjectsメソッド](#getdatawithrelationobjectsメソッド)
* [getDataListWithRelationObjectsメソッド](#getdatalistwithrelationobjectsメソッド)
* [getPaginateDataListWithRelationObjectsメソッド](#getpaginatedatalistwithrelationobjectsメソッド)
* [getDataWithLocationメソッド](#getdatawithlocationメソッド)
* [getDataListWithLocationメソッド](#getdatalistwithlocationメソッド)
* [getPaginateDataListWithLocationメソッド](#getpaginatedatalistwithlocationメソッド)
* [getFieldDataListメソッド](#getfielddatalistメソッド)
* [getDataFromQRCodeメソッド](#getdatafromqrcodeメソッド)

---

## getDataListメソッド

BaaS@rakuzaに設定されているオブジェクトのデータを、リストで複数件取得します。

検索条件およびソート条件を指定して取得することも可能です。

```js
RKZClient.getDataList(objectId, searchConditions, sortConditions, success, error);
```

* **objectId**: `String` オブジェクトID (必須)

* **searchConditions**: `Array` [[RKZSearchConditionオブジェクト|RKZSearchCondition]]の配列

    検索条件を指定します。

* **sortConditions**: `Array` [[RKZSortConditionオブジェクト|RKZSortCondition]]の配列

    ソート条件を指定します。

* **extensionAttrribute**:`Object`　オブジェクトデータ取得時の拡張パラメータが指定できます。(任意)

    お気に入りとして登録された内容を取得する場合は、以下のパラメータを指定します。

    ```js
    {
        user_access_token: "user_access_tokenXXX",
        show_favorite: ture,
        show_favorite_summary: ture
    }
    ```
    - **user_access_token**: `String`

        + `extensionAttribute`の`show_favorite`パラメータを指定する場合  
        + `searchCondition`の`withFavorite`条件を指定する場合  

        は、必ず指定します。

    - **show_favorite**: `Boolean`

        お気に入りとして登録しているかの状況を取得する場合`true`を設定します。  
        `show_favorite`引数をした場合のオブジェクトデータの取得結果は、オブジェクトデータ情報オブジェクトの[登録されたお気に入り情報付きオブジェクトデータについて](Objects#登録されたお気に入り情報付きオブジェクトデータについて)の形式で格納されます。

    - **show_favorite_summary**: `Boolean`

        オブジェクトデータをお気に入りとして登録したユーザーの件数を取得する場合`true`を設定します。  
        `show_favorite_summary`引数をした場合のオブジェクトデータの取得結果は、オブジェクトデータ情報オブジェクトの[登録されたお気に入り情報付きオブジェクトデータについて](Objects#登録されたお気に入り情報付きオブジェクトデータについて)の形式で格納されます。

    :information_source: オブジェクトデータのお気に入りを管理するには、[お気に入り管理API](FavoriteAPI)を参照してください。

* **success**: `function` 成功時コールバック関数

    ```js
    function(datas) {
        // 成功時の処理
    }
    ```

    - **datas**: `Array` [オブジェクトデータ情報オブジェクト](Objects#オブジェクトデータ情報オブジェクト)の配列

* **error**: `function` [失敗時のコールバック関数](ErrorCallback)

---

##  getPaginateDataListメソッド

BaaS@rakuzaに設定されているオブジェクトのデータを、取得する件数 (limit) と取得する開始位置 (offset) を指定して、リストの形式で複数件数取得します。

検索条件およびソート条件を指定して、絞り込んだ結果にlimitとoffsetを指定することも可能です。

```js
RKZClient.getPaginateDataList(objectId, limit, offset, searchConditions, sortConditions, success, error);
```

* **objectId**: `String` オブジェクトID (必須)

* **limit**: `Number` 取得する件数 (必須)

* **offset**: `Number` 取得するデータの開始位置 (必須)

    0〜の開始位置 (レコード位置) を指定します。

* **searchConditions**: `Array` [RKZSearchConditionオブジェクト](RKZSearchCondition)の配列

    検索条件を指定します。

* **sortConditions**: `Array` [RKZSortConditionオブジェクト](RKZSortCondition)の配列

    ソート条件を指定します。

* **extensionAttrribute**:`Object`　オブジェクトデータ取得時の拡張パラメータが指定できます。(任意)

    お気に入りとして登録された内容を取得する場合は、以下のパラメータを指定します。

    ```js
    {
        user_access_token: "user_access_tokenXXX",
        show_favorite: ture,
        show_favorite_summary: ture
    }
    ```
    - **user_access_token**: `String`

        + `extensionAttribute`の`show_favorite`パラメータを指定する場合  
        + `searchCondition`の`withFavorite`条件を指定する場合  

        は、必ず指定します。

    - **show_favorite**: `Boolean`

        お気に入りとして登録しているかの状況を取得する場合`true`を設定します。  
        `show_favorite`引数をした場合のオブジェクトデータの取得結果は、オブジェクトデータ情報オブジェクトの[登録されたお気に入り情報付きオブジェクトデータについて](Objects#登録されたお気に入り情報付きオブジェクトデータについて)の形式で格納されます。

    - **show_favorite_summary**: `Boolean`

        オブジェクトデータをお気に入りとして登録したユーザーの件数を取得する場合`true`を設定します。  
        `show_favorite_summary`引数をした場合のオブジェクトデータの取得結果は、オブジェクトデータ情報オブジェクトの[登録されたお気に入り情報付きオブジェクトデータについて](Objects#登録されたお気に入り情報付きオブジェクトデータについて)の形式で格納されます。

    :information_source: オブジェクトデータのお気に入りを管理するには、[お気に入り管理API](FavoriteAPI)を参照してください。

* **success**: `function` 成功時コールバック関数

    ```js
    function(data) {
        // 成功時の処理
    }
    ```

    - **data**: `Object` [ページング情報オブジェクト](Objects#ページング情報オブジェクト)

* **error**: `function` [失敗時のコールバック関数](ErrorCallback)

---

##  getDataメソッド

BaaS@rakuzaに設定されているオブジェクトのデータを、コードを指定して一件取得します。

```js
RKZClient.getData(objectId, code, success, error);
```

* **objectId**: `String` オブジェクトID (必須)

* **code**: `String` コード (必須)

* **success**: `function` 成功時コールバック関数

    ```js
    function(data) {
        // 成功時の処理
    }
    ```

    - **data**: `Object` [オブジェクトデータ情報オブジェクト](Objects#オブジェクトデータ情報オブジェクト)

* **error**: `function` [失敗時のコールバック関数](ErrorCallback)

---

##  addDataメソッド

BaaS@rakuzaに設定されているオブジェクトにデータを追加します。

```js
RKZClient.addData(data, success, error);
```

* **data**: `Object` [オブジェクトデータ情報オブジェクト](Objects#オブジェクトデータ情報オブジェクト)

* **success**: `function` 成功時コールバック関数

    ```js
    function(statusCode) {
        // 成功時の処理
    }
    ```

    - **statusCode**: `String` 正常終了のステータスコード

* **error**: `function` [失敗時のコールバック関数](ErrorCallback)

#### :information_source: 画像ファイルを登録するには

画像ファイルを登録するには、オブジェクトデータの項目定義で、画像フィールドを登録します。
追加した画像フィールドは [オブジェクトデータ情報オブジェクトの汎用データプロパティ](Objects#オブジェクトデータ情報オブジェクト) に格納されます。
画像フィールドに対して、 [FileType](FileTypeAPI) を設定します。

```js
objectData.attributes["image_field"] = RKZFileType.jpg("picture01", base64data);
```

---

##  editDataメソッド

BaaS@rakuzaに設定されているオブジェクトのデータを、コードを指定して一件更新します。

```js
RKZClient.editData(data, success, error);
```

* **data**: `Object` [オブジェクトデータ情報オブジェクト](Objects#オブジェクトデータ情報オブジェクト)

* **success**: `function` 成功時コールバック関数

    ```js
    function(statusCode) {
        // 成功時の処理
    }
    ```

    - **statusCode**: `String` 正常終了のステータスコード

* **error**: `function` [失敗時のコールバック関数](ErrorCallback)

#### :information_source: 画像ファイルを登録するには

画像ファイルを登録するには、オブジェクトデータの項目定義で、画像フィールドを登録します。
追加した画像フィールドは [オブジェクトデータ情報オブジェクトの汎用データプロパティ](Objects#オブジェクトデータ情報オブジェクト) に格納されます。
画像フィールドに対して、 [FileType](FileTypeAPI) を設定します。

```js
objectData.attributes["image_field"] = RKZFileType.jpg("picture01", base64data);
```

---

##  deleteDataメソッド

BaaS@rakuzaに設定されているオブジェクトのデータを、検索条件を指定して削除します。

```js
RKZClient.deleteData(objectId, searchConditions, success, error);
```

* **objectId**: `String` オブジェクトID (必須)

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

---

##  deleteAllDataメソッド

BaaS@rakuzaに設定されているオブジェクトのデータを、すべて削除します。

```js
RKZClient.deleteAllData(objectId, success, error);
```

* **objectId**: `String` オブジェクトID (必須)

* **success**: `function` 成功時コールバック関数

    ```js
    function(deleteCount) {
        // 成功時の処理
    }
    ```

  - **deleteCount**: `Number` 削除データ件数

* **error**: `function` [失敗時のコールバック関数](ErrorCallback)

##  getDataWithRelationObjectsメソッド

BaaS@rakuzaに設定されているオブジェクトのデータを、コードを指定して一件取得します。

オブジェクトの項目に「関連オブジェクト」が設定されているフィールドがある場合は、関連オブジェクトの内容を結合して返却します。
関連オブジェクトの内容は、取得したオブジェクトのデータ内に、**{関連オブジェクトを指定したフィールド名}_objects** というフィールドに格納されます。

```js
RKZClient.getDataWithRelationObjects(objectId, code, treeCount, success, error);
```

* **objectId**: `String` オブジェクトID (必須)

* **code**: `String` コード (必須)

* **treeCount**: `Number` 関連オブジェクトの取得階層数 (任意)

    関連オブジェクトが複数階層で設定されている場合、取得する階層数を指定します。

    未指定 もしくは null を指定した場合、最大3階層を返却します。

* **success**: `function` 成功時コールバック関数

    ```js
    function(data) {
        // 成功時の処理
    }
    ```

    - **data**: `Object` [オブジェクトデータ情報オブジェクト](Objects#オブジェクトデータ情報オブジェクト)

* **error**: `function` [失敗時のコールバック関数](ErrorCallback)

---

##  getDataListWithRelationObjectsメソッド

BaaS@rakuzaに設定されているオブジェクトのデータを、リストで複数件取得します。

オブジェクトの項目に「関連オブジェクト」が設定されているフィールドがある場合は、関連オブジェクトの内容を結合して返却します。
関連オブジェクトの内容は、取得したオブジェクトのデータ内に、**{関連オブジェクトを指定したフィールド名}_objects** というフィールドに格納されます。

検索条件およびソート条件を指定して取得することも可能です。

```js
RKZClient.getDataListWithRelationObjects(objectId, treeCount, searchConditions, sortConditions, success, error);
```

* **objectId**: `String` オブジェクトID (必須)

* **treeCount**: `Number` 関連オブジェクトの取得階層数 (任意)

    関連オブジェクトが複数階層で設定されている場合、取得する階層数を指定します。

    未指定 もしくは null を指定した場合、最大3階層を返却します。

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

    - **datas**: `Array` [オブジェクトデータ情報オブジェクト](Objects#オブジェクトデータ情報オブジェクト)の配列

* **error**: `function` [失敗時のコールバック関数](ErrorCallback)

---

##  getPaginateDataListWithRelationObjectsメソッド

BaaS@rakuzaに設定されているオブジェクトのデータを、取得する件数 (limit) と取得する開始位置 (offset) を指定して、リストの形式で複数件数取得します。

取得対象のオブジェクト項目に「関連オブジェクト」が設定されている項目がある場合は、関連オブジェクトの内容を結合して返却します。関連オブジェクトの内容は、取得したオブジェクトデータのattributes内に **{関連オブジェクトを指定したフィールド名}_objects** というフィールドに格納されます。**{関連オブジェクトを指定したフィールド名}_objects** の内容は、指定されたオブジェクトデータの [オブジェクトデータ情報オブジェクト](Objects#オブジェクトデータ情報オブジェクト) として復帰されます。

検索条件およびソート条件を指定して、絞り込んだ結果にlimitとoffsetを指定することも可能です。

```js
RKZClient.getPaginateDataListWithRelationObjects(objectId, limit, offset, treeCount, searchConditions, sortConditions, success, error);
```

* **objectId**: `String` オブジェクトID (必須)

* **limit**: `Number` 取得する件数 (必須)

* **offset**: `Number` 取得するデータの開始位置 (必須)

    0〜の開始位置 (レコード位置) を指定します。

* **treeCount**: `Number` 関連オブジェクトの取得階層数 (任意)

    関連オブジェクトが複数階層で設定されている場合、取得する階層数を指定します。

    未指定 もしくは null を指定した場合、最大3階層を返却します。

* **searchConditions**: `Array` [RKZSearchConditionオブジェクト](RKZSearchCondition)の配列

    検索条件を指定します。

* **sortConditions**: `Array` [RKZSortConditionオブジェクト](RKZSortCondition)の配列

    ソート条件を指定します。

* **success**: `function` 成功時コールバック関数

    ```js
    function(data) {
        // 成功時の処理
    }
    ```

    - **data**: `Object` [ページング情報オブジェクト](Objects#ページング情報オブジェクト)

* **error**: `function` [失敗時のコールバック関数](ErrorCallback)

---

##  getDataWithLocationメソッド

BaaS@rakuzaに設定されているオブジェクトのデータを、コードを指定して一件取得します。

オブジェクトの項目にスポットオブジェクトのフィールドを定義している場合、引数に渡す`location`の`latitude`、`longitude`とスポットオブジェクトの緯度経度`latitude_longitude`フィールドを比較して、locationの位置情報に近いスポットオブジェクトを設定しているオブジェクト順に並べ替えて抽出します。

:warning: **`latitude`と`longitude`はどちらも必ず指定する必要があります。**

`location`の`range`を指定すると、`location`の`latitude`、`longitude`を中心地とした半径`range`内に該当するスポットを抽出します。

:warning: **`range`を指定する場合は、`latitude`、`longitude`のどちらも指定しておく必要があります。**

スポットオブジェクトが定義されていないオブジェクトを指定した場合、検索結果なし (空のリストオブジェクト) が復帰されます。

スポットオブジェクトの内容は、取得したスポットオブジェクトの`attributes`内に、**{スポットオブジェクトを指定したフィールド名}_objects** というフィールドに格納されます。

```js
RKZClient.getDataWithLocation(objectId, code, location, spotFieldName, success, error);
```

* **objectId**: `String` オブジェクトID (必須)

* **code**: `String` コード (必須)

* **location**: `Object` 位置検索条件オブジェクト

    ```js
    {
        latitude : 34.601695,       // 緯度情報。経度と合わせて指定する。
        longitude : 133.765923,     // 経度情報。緯度と合わせて指定する。
        range: 0.1                  // 範囲情報。単位は km。緯度＋経度情報と合わせて指定する。
    }
    ```

* **spotName**: `String` スポットオブジェクトを指定しているフィールドの名前

    スポットオブジェクトに関連付けしているフィールドが、１項目しかない場合は省略可能です。
    複数の項目を指定している場合、この項目に指定したフィールド名をスポット検索条件として利用します。

* **success**: `function` 成功時コールバック関数

    ```js
    function(data) {
        // 成功時の処理
    }
    ```

    - **data**: `Object` [オブジェクトデータ情報オブジェクト](Objects#オブジェクトデータ情報オブジェクト)

* **error**: `function` [失敗時のコールバック関数](ErrorCallback)

---

##  getDataListWithLocationメソッド

BaaS@rakuzaに設定されているオブジェクトのデータを、リストで複数件取得します。

オブジェクトの項目にスポットオブジェクトのフィールドを定義している場合、引数に渡す`location`の`latitude`、`longitude`とスポットオブジェクトの緯度経度`latitude_longitude`フィールドを比較して、`location`の位置情報に近いスポットオブジェクトを設定しているオブジェクト順に並べ替えて抽出します。

:warning: **`latitude`と`longitude`はどちらも必ず指定する必要があります。**

`location`の`range`を指定すると、`location`の`latitude`、`longitude`を中心地とした半径`range`内に該当するスポットを抽出します。

:warning: **`range`を指定する場合は、`latitude`、`longitude`のどちらも指定しておく必要があります。**

スポットオブジェクトが定義されていないオブジェクトを指定した場合、検索結果なし (空のリストオブジェクト) が復帰されます。

スポットオブジェクトの内容は、取得したスポットオブジェクトの`attributes`内に、**{スポットオブジェクトを指定したフィールド名}_objects** というフィールドに格納されます。

```js
RKZClient.getDataListWithLocation(objectId, location, spotFieldName, searchConditions, sortConditions, success, error);
```

* **objectId**: `String` オブジェクトID (必須)

* **location**: `Object` 位置検索条件オブジェクト

    ```js
    {
        latitude : 34.601695,       // 緯度情報。経度と合わせて指定する。
        longitude : 133.765923,     // 経度情報。緯度と合わせて指定する。
        range: 0.1                  // 範囲情報。単位はkm。緯度＋経度情報と合わせて指定する。
    }
    ```

* **spotName**: `String` スポットオブジェクトを指定しているフィールドの名前

    スポットオブジェクトに関連付けしているフィールドが、１項目しかない場合は省略可能です。
    複数の項目を指定している場合、この項目に指定したフィールド名をスポット検索条件として利用します。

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

    - **datas**: `Array` [オブジェクトデータ情報オブジェクト](Objects#オブジェクトデータ情報オブジェクト)の配列

* **error**: `function` [失敗時のコールバック関数](ErrorCallback)

---

##  getPaginateDataListWithLocationメソッド

BaaS@rakuzaに設定されているオブジェクトのデータを、取得する件数`limit`と取得する開始位置 `offset`を指定して、リストの形式で複数件数取得します。

検索条件およびソート条件を指定して、絞り込んだ結果に`limit`と`offset`を指定することも可能です。

オブジェクトの項目にスポットオブジェクトのフィールドを定義している場合、引数に渡す`location`の`latitude`、`longitude`とスポットオブジェクトの緯度経度`latitude_longitude`フィールドを比較して、`location`の位置情報に近いスポットオブジェクトを設定しているオブジェクト順に並べ替えて抽出します。

:warning: **`latitude`と`longitude`はどちらも必ず指定する必要があります。**

`location`の`range`を指定すると、`location`の`latitude`、`longitude`を中心地とした半径`range`内に該当するスポットを抽出します。

:warning: **`range`を指定する場合は、`latitude`、`longitude`のどちらも指定しておく必要があります。**

スポットオブジェクトが定義されていないオブジェクトを指定した場合、検索結果なし (空のリストオブジェクト) が復帰されます。

スポットオブジェクトの内容は、取得したスポットオブジェクトの`attributes`内に、**{スポットオブジェクトを指定したフィールド名}_objects** というフィールドに格納されます。

```js
RKZClient.getPaginateDataListWithLocation(objectId, limit, offset, location, spotFieldName, searchConditions, sortConditions, success, error);
```

* **objectId**: `String` オブジェクトID (必須)

* **limit**: `Number` 取得する件数 (必須)

* **offset**: `Number` 取得するデータの開始位置 (必須)

    0〜の開始位置 (レコード位置) を指定します。

* **location**: `Object` 位置検索条件オブジェクト

    ```js
    {
        latitude : 34.601695,       // 緯度情報。経度と合わせて指定する。
        longitude : 133.765923,     // 経度情報。緯度と合わせて指定する。
        range: 0.1                  // 範囲情報。単位は km。緯度＋経度情報と合わせて指定する。
    }
    ```

* **spotFieldName**: `String` スポットオブジェクトを指定しているフィールドの名前

    スポットオブジェクトに関連付けしているフィールドが、１項目しかない場合は省略可能です。
    複数の項目を指定している場合、この項目に指定したフィールド名をスポット検索条件として利用します。

* **searchConditions**: `Array` [RKZSearchConditionオブジェクト](RKZSearchCondition)の配列

    検索条件を指定します。

* **sortConditions**: `Array` [RKZSortConditionオブジェクト](RKZSortCondition)の配列

    ソート条件を指定します。

* **success**: `function` 成功時コールバック関数

    ```js
    function(data) {
        // 成功時の処理
    }
    ```

    - **data**: `Object` [ページング情報オブジェクト](Objects#ページング情報オブジェクト)

* **error**: `function` [失敗時のコールバック関数](ErrorCallback)

---

##  getFieldDataListメソッド

BaaS@rakuzaに設定されているオブジェクトのフィールド定義情報を、リストで取得します。

```js
RKZClient.getFieldDataList(objectId, visibleFieldOnly, success, error);
```

* **objectId**: `String` オブジェクトID (必須)

* **visibleFieldOnly**: `Boolean` 表示項目のみ対象 (任意)。 true:表示項目のみ, false:表示項目以外も対象

* **success**: `function` 成功時コールバック関数

    ```js
    function(fields) {
        // 成功時の処理
    }
    ```

    - **fields**: `Object` [フィールド情報オブジェクト](Objects#フィールド情報オブジェクト)

* **error**: `function` [失敗時のコールバック関数](ErrorCallback)

---

## getDataFromQRCodeメソッド

BaaS@rakuzaに設定されているオブジェクトのデータを、QRコードの値を指定して一件取得します。

```js
RKZClient.getDataFromQRCode(qrCode, success, error);
```

* **qrCode**: `String` QRコード値 (必須)

    :information_source: 読み込みできるQRコードの値は、オブジェクトデータに定義した `QRコード` フィールドで生成されたQRコードイメージからQRコードリーダーで読み込んだ時に取得できます。

    :warning: オブジェクトデータに定義した `QRコード` フィールドで生成されたQRコードイメージからQRコード値を取得する処理は、各アプリケーションで個別に作成する必要があります。


* **success**: `function` 成功時コールバック関数

    ```js
    function(data) {
        // 成功時の処理
    }
    ```

    - **data**: `Object` [オブジェクトデータ情報オブジェクト](Objects#オブジェクトデータ情報オブジェクト)

* **error**: `function` [失敗時のコールバック関数](ErrorCallback)


