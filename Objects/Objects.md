# 情報オブジェクト

APIで取得する各種情報オブジェクトのプロパティ一覧です。

ここで記載する内容は主にBaaS@rakuza提供時の初期状態を元にしております。

BaaS@rakuzaの項目設定によって各オブジェクトのプロパティは動的に変化します。

## 汎用データプロパティについて

オブジェクト型の`attributes`プロパティを持っている場合は、主に以下の情報が格納されています。

* 初期状態から項目設定で追加した項目などが格納されます

* 他オブジェクトと紐づいたコード項目がある場合はその名称が格納されます

## BaaS@rakuzaで利用できる情報オブジェクト

* [アプリケーション設定情報オブジェクト](#アプリケーション設定情報オブジェクト)
* [オブジェクトデータ情報オブジェクト](#オブジェクトデータ情報オブジェクト)
* [ページング情報オブジェクト](#ページング情報オブジェクト)
* [ユーザー情報オブジェクト](#ユーザー情報オブジェクト)
* [ユーザー詳細情報オブジェクト](#ユーザー詳細情報オブジェクト)
* [コンタクト情報オブジェクト](#コンタクト情報オブジェクト)
* [お知らせ情報オブジェクト](#お知らせ情報オブジェクト)
* [お知らせ既読情報オブジェクト](#お知らせ既読情報オブジェクト)
* [ビーコン情報オブジェクト](#ビーコン情報オブジェクト)
* [スポット情報オブジェクト](#スポット情報オブジェクト)
* [ビーコン検知コンタクト情報オブジェクト](#ビーコン検知コンタクト情報オブジェクト)
* [クーポン情報オブジェクト](#クーポン情報オブジェクト)
* [マイクーポン情報オブジェクト](#マイクーポン情報オブジェクト)
* [フィールド情報オブジェクト](#フィールド情報オブジェクト)
* [お気に入り情報オブジェクト](#お気に入り情報オブジェクト)
* [お気に入り集計情報オブジェクト](#お気に入り集計情報オブジェクト)
* [エラー情報オブジェクト](#エラー情報オブジェクト)


## アプリケーション設定情報オブジェクト

|プロパティ名|データ型|説明|
|---|---|---|
|name|`String`|アプリ名称|
|short_name|`String`|短縮名称|
|version_android|`String`|アプリバージョン(Android)|
|version_ios|`String`|アプリバージョン(iOS)|
|app_end_dte|`Date`|アプリ公開終了日付|
|app_end_flg|`Boolean`|アプリ公開終了フラグ|
|app_end_message|`String`|アプリ公開終了メッセージ|

```js
{
    name: "アプリ名称",
    short_name: "アプリ略称",
    version_android: "1.0.1",
    version_ios: "1.0.1",
    app_end_dte: "2020-12-31",
    app_end_flg: false,
    app_end_message: "本サービスは終了しました。",
}
```

## オブジェクトデータ情報オブジェクト

|プロパティ名|データ型|説明|
|---|---|---|
|object_id|`String`|オブジェクトID|
|code|`String`|コード|
|name|`String`|名称|
|short_name|`String`|短縮名称|
|sort_no|`Number`|順序|
|sys_favorite|`Object`|[お気に入り情報オブジェクト](#お気に入り情報オブジェクト)|
|sys_favorite_sum|`Object`|[お気に入り集計情報オブジェクト](#お気に入り集計情報オブジェクト)|
|attributes|`Object`|[汎用データプロパティ](#汎用データプロパティについて)|

```js
{
    object_id: "sample_object",
    code: "0001",
    name: "サンプル名称",
    short_name: "サンプル短縮名称",
    sort_no: 1,
    attributes: {
        add_item1: "追加項目データ１",
        add_item2: "追加項目データ２"
    }
}
```

#### 関連オブジェクト付きオブジェクトデータについて

関連オブジェクト付きのデータ抽出API(`getDataWithRelationObjects`,`getDataListWithRelationObject`,`getPaginateDataListWithRelationObject`,`getDataWithLocation`,`getDataListWithLocation`,`getPaginateDataListWithLocation`)を呼び出した場合、`attributes`フィールドの中に **{関連付けされたフィールド名}_objects** という項目が作成され、関連付けしたオブジェクト情報が格納されます。

**例) スポットオブジェクトを[stamp_rally_spot_cd]項目に関連付けした場合の抽出結果です。**

```js
{
    object_id: "stamp_rally_spot",
    sort_no: 2,
    code: "0002",
    name: "スタンプラリースポット２",
    short_name: null,
    not_use_flg: false,
    sys_insert_date: "2017-01-21 10:17:19+0900",
    sys_update_date: "2017-07-03 13:32:32+0900",
    attributes: {
            stamp_rally_cd: "0001",
            stamp_rally_cd_name: "サンプルスタンプラリー",
            stamp_rally_spot_cd: "0081",
            stamp_rally_spot_cd_name: "サンプルスポット２",
            stamp_rally_spot_cd_objects: {
                sort_no: "2",
                code: "0081",
                name: "サンプルスポット２",
                short_name: "サンプルスポット２",
                beacon: "",
                beacon_name: ""
                latitude_longitude: "34.602446∀133.765669∀",
                latitude: "34.602446",
                longitude: "133.765669",
                distance: "0.0856993229031538",
                pixel_position_x: "",
                pixel_position_y: "",
                beacon_range_for_iphone: "",
                beacon_range_for_android: "",
                not_use_flg: "0",
                not_edit_flg: "0",
                not_delete_flg: "0",
                sys_insert_date: "2017-01-20 17:41:43",
                sys_update_date: "2017-01-20 17:41:56",
            },
            not_delete_flg: "0",
            not_edit_flg: "0"
    }
}
```

#### 登録されたお気に入り情報付きオブジェクトデータについて

API( '[getDataList](DataAPI#getdatalistメソッド)', '[getPaginateDataList](DataAPI#getpaginatedatalistメソッド)' )を呼び出す際に、`extensionAttributet`パラメータを指定すると、**sys_favorite** という項目が作成され、

+ 呼び出したユーザーがお気に入り登録しているかの状態
    + **is_favorite** お気に入り登録をしたかどうかの状態(`false`:未登録、`true`:登録)
    + **favorite_date** `is_favorite`が`true`の時、お気に入りを登録した日時が格納される
+ 該当のオブジェクトデータにお気に入り登録されている件数

が格納されます。

**例) お気に入りに登録したsample情報を取得した場合の抽出結果です。**

```js
[{
    object_id: "sample",
    sort_no: 1,
    code: "0001",
    name: "サンプル1",
    short_name: null,
    not_use_flg: false,
    sys_insert_date: "2019-06-07 12:00:00+0900",
    sys_update_date: "2019-06-07 12:00:00+0900",
    sys_favorite: {
        is_favorite: true,
        favorite_date: "2019-06-07 12:00:00+0900"
    },
    sys_favorite_sum: {
        favorite_count: 3
    }
},
{
    object_id: "sample",
    sort_no: 2,
    code: "0002",
    name: "サンプル2",
    short_name: null,
    not_use_flg: false,
    sys_insert_date: "2019-06-07 12:00:00+0900",
    sys_update_date: "2019-06-07 12:00:00+0900",
    sys_favorite: {
        is_favorite: false,
        favorite_date: null
    },
    sys_favorite_sum: {
        favorite_count: 0
    }
}]
```

お気に入り登録がされていないオブジェクトデータの場合、`is_favorite`は`false`、`favorite_date`は`null`が格納されます。
お気に入り登録がされているオブジェクトデータの場合、`is_favorite`は`true`、`favorite_date`はお気に入り登録した日時が格納されます。

`favorite_count`にお気に入り登録件数が格納されます。

:warning: v2.0.0未満では、`sys_favorite`と`sys_favorite_sum`は`attributes`フィールドの中に項目が作成されます。

#### 画像フィールドについて

オブジェクトデータ情報オブジェクトに画像フィールドを追加した場合、[汎用データプロパティ](#汎用データプロパティについて)に格納されて復帰されます。

**例) オブジェクトデータ：photo の picture フィールドに画像を設定した状態で、getData した場合の抽出結果です。**

```js
{
    "object_id": "photo",
    "code": "0019",
    "name": "20200220101719203",
    "not_use_flg": false,
    "short_name": "",
    "sort_no": 17,
    "sys_insert_date": "2020-02-20 10:17:19+0900",
    "sys_update_date": "2020-03-03 17:08:08+0900",
    "attributes": {
        "picture_url": "https://cloud.raku-za.jp/apps/xxxxx/Image/users/4768_247_201_1583222888060.jpg",
        "picture": "4768_247_201_1583222888060.jpg",
        "not_edit_flg": "0",
        "not_delete_flg": "0"
    }
}
```

## ページング情報オブジェクト

|プロパティ名|データ型|説明|
|---|---|---|
|limit|`Number`|取得条件に指定した limit 値|
|offset|`Number`|取得条件に指定した offset 値|
|result_cnt|`Number`|取得条件にマッチしたデータの総件数 (limit, offset は対象外)|
|datas|`Array<Object>`|オブジェクトの配列。ページングに対応したオブジェクト（[オブジェクトデータ情報オブジェクト](#オブジェクトデータ情報オブジェクト)、[お知らせ情報オブジェクト](#お知らせ情報オブジェクト)、[ユーザー詳細情報オブジェクト](#ユーザー詳細情報オブジェクト)）が格納されます。|

```js
{
    limit: 10,
    offset: 0,
    result_cnt: 201,
    datas: [
    ]
}
```

## ユーザー情報オブジェクト

|プロパティ名|データ型|説明|
|---|---|---|
|user_no|`String`|ユーザーNp|
|sex_cd|`String`|性別|
|business_class_cd|`String`|職業|
|state_cd|`String`|都道府県|
|age_config|`String`|年代|
|user_name|`String`|氏名|
|user_last_name|`String`|姓|
|user_first_name|`String`|名|
|user_furigana|`String`|フリガナ|
|user_last_furigana|`String`|セイ|
|user_first_furigana|`String`|メイ|
|birth_day|`Date`|生年月日|
|tel_no_1|`String`|電話番号|
|mail_address_1|`String`|メールアドレス|
|join_dte|`Date`|登録日|
|point|`Number`|ポイント数|
|user_access_token|`String`|ユーザーアクセストークン|
|attributes|`Object`|[汎用データプロパティ](#汎用データプロパティについて)|

```js
{
    user_no: "APP00001",
    sex_cd: "0001",
    business_class_cd: "0001",
    state_cd: "0001",
    age_config: "0001",
    user_name: "東京 太郎",
    user_last_name: "東京",
    user_first_name: "太郎",
    user_furigana: "トウキョウ タロウ",
    user_last_furigana: "トウキョウ",
    user_first_furigana: "タロウ",
    birth_day: "2000-01-01",
    tel_no_1: "0120-542-070",
    mail_address_1: "rakuza@pscsrv.co.jp",
    join_dte: "2017-01-23",
    point: 10,
    user_access_token: "",
    attributes: {
        add_item1: "追加項目データ１",
        add_item2: "追加項目データ２"
    }
}
```

## ユーザー詳細情報オブジェクト

|プロパティ名|データ型|説明|
|---|---|---|
|object_id|`String`|オブジェクトID|
|id|`String`|ユーザー詳細ID|
|code|`String`|コード|
|sort_no|`Number`|順序|
|object_sort_no|`Number`|並び順(オブジェクト別)|
|user_no|`String`|顧客番号|
|visibility|`String`|公開範囲|
|sys_insert_date|`Date`|登録日時|
|sys_update_date|`Date`|更新日時|
|sys_favorite|`Object`|[お気に入り情報オブジェクト](#お気に入り情報オブジェクト)|
|sys_favorite_sum|`Object`|[お気に入り集計情報オブジェクト](#お気に入り集計情報オブジェクト)|
|attributes|`Object`|[汎用データプロパティ](#汎用データプロパティについて)|

```js
{
    object_id: "sample_object",
    id: "8bc...qg==",
    code: "0001",
    sort_no: 1,
    object_sort_no: 1,
    user_no: "APP00001",
    visibility: "0001",
    sys_insert_date: "2022-02-14 12:00:00+0900",
    sys_update_date: "2022-02-14 12:00:00+0900",
    sys_favorite: {
        is_favorite: true,
        favorite_date: "2022-02-14 12:00:00+0900"
    },
    sys_favorite_sum: {
        favorite_count: 3
    },
    attributes: {
        add_item1: "追加項目データ１",
        add_item2: "追加項目データ２"
    }
}
```

## コンタクト情報オブジェクト

|プロパティ名|データ型|説明|
|---|---|---|
|contact_no|`String`|コンタクト番号
|contact_date|`Date`|日時
|contact_class_cd|`String`|コンタクト種別
|contact_method_class_cd|`String`|コンタクト方法種別
|remarks|`String`|備考
|contact_item_no|`String`|イベント番号
|contact_item_name|`String`|イベント名称
|entry_no|`String`|申込番号
|status_cd|`String`|状態
|place_cd|`String`|場所
|point|`Number`|ポイント数
|coupon_cd|`String`|クーポンコード
|quantity|`Number`|数量
|beacon_id|`String`|ビーコンID
|beacon_spot_cd|`String`|ビーコンスポットコード
|rssi|`Number`|受信電波強度
|stamp_rally_cd|`String`|スタンプラリーコード
|stamp_rally_spot_cd|`String`|スタンプラリースポットコード
|attributes|`Object`|[汎用データプロパティ](#汎用データプロパティについて)|

``` js
{
    contact_no: "1",
    contact_date: "2017-01-23 12:10:05+0900",
    contact_class_cd: "0001",
    contact_method_class_cd: "0003",
    remarks: "",
    contact_item_no: "MK00001",
    contact_item_name: "アプリユーザー",
    entry_no: "MA100013",
    status_cd: "1002",
    place_cd: null,
    point: null,
    coupon_cd: null,
    quantity: null,
    beacon_id: null,
    beacon_spot_cd: null,
    rssi: null,
    stamp_rally_cd: null,
    stamp_rally_spot_cd: null,
    attributes: {
        contact_class_cd_name: "顧客登録",
        contact_method_class_cd_name: "WEB",
        status_cd_name: "本登録",
        place_cd_name: null,
        coupon_cd_name: null,
        beacon_spot_cd_name: null,
        stamp_rally_cd_name: null,
        stamp_rally_spot_cd_name: null,
        add_item1: "追加項目データ１",
        add_item2: "追加項目データ２"
    }
}
```

## お知らせ情報オブジェクト

|プロパティ名|データ型|説明|
|---|---|---|
|news_id|`String`|お知らせID|
|tenant_id|`String`|テナントID|
|title|`String`|タイトル|
|description|`String`|内容|
|author|`String`|発信者|
|release_flg|`Boolean`|公開フラグ|
|release_end_date|`Date`|公開開始日時|
|release_from_date|`Date`|公開終了日時|
|category|`String`|カテゴリコード|
|category_name|`String`|カテゴリ名称|
|genre|`String`|ジャンルコード|
|genre_name|`String`|ジャンル名称|
|photo|`String`|画像URL|
|url|`String`|詳細URL|
|date|`Date`|作成日付|
|readed_flg|`Boolean`|既読フラグ|
|readed_dte|`Date`|既読日時|
|is_favorite|`Boolean`|ユーザー自身がお気に入り登録している場合`true`|
|favorite_date|`Date`|お気に入り更新日時|
|favorite_count|`Number`|お気に入り件数|
|attributes|`Object`|[汎用データプロパティ](#汎用データプロパティについて)|

```js
{
    news_id: "1",
    tenat_id: "99999",
    title: "BaaS@rakuza正式リリース",
    description: "BaaS@rakuzaが正式にリリースされました",
    author: "ピープルソフトウェア",
    release_flg: true,
    release_end_date: "2018-01-24 13:00:00+0900",
    release_from_date: "2017-01-24 13:00:00+0900",
    category: "0001",
    category_name: "(サンプル)",
    genre: "0001",
    genre_name: "(サンプル)",
    photo: "https://cloud.raku-za.jp/apps/sample/Image/users/1_45_37_1485103181107.png",
    url: "http://www.raku-za.jp/baas/",
    date: "2017-01-20 00:00:00+0900",
    readed_flg: true,
    readed_dte: "2019-06-04 12:34:56+0900",
    is_favorite: true,
    favorite_date: "2019-06-07 12:00:00+0900",
    favorite_count: 3
}
```

お知らせが未読状態の場合、`readed_flg`は`false`、`readed_dte`は`null`が格納されます。  
お知らせが既読状態の場合、`readed_flg`は`true`、`readed_dte`は既読登録した日時が格納されます。  

:warning: v2.0.0未満では、`readed_flg`と`readed_dte`は`attributes`フィールドの中に項目が作成されます。

## お知らせ既読情報オブジェクト

|プロパティ名|データ型|説明|
|---|---|---|
|news_id|`String`|お知らせID|
|news_tenant_id|`String`|テナントID|
|read_date|`Date`|既読日時|
|read_flg|`Boolean`|既読フラグ|

```js
{
    news_id: "1",
    news_tenant_id: "99999",
    read_date: "2017-01-23 13:00:00+0900",
    read_flg: true
}
```

:information_source: v1.2.0より、お知らせ既読情報オブジェクトを取得する (getNewsReadHistoryListメソッド)[NewsAPI#getnewsreadhistorylistメソッド], (getNewsReadHistoryメソッド)[NewsAPI#getnewsreadhistoryメソッド] は非推奨となりました。

## ビーコン情報オブジェクト

|プロパティ名|データ型|説明|
|---|---|---|
|code|`String`|コード|
|name|`String`|ビーコン端末名称|
|short_name|`String`|短縮名称|
|beacon_type_cd|`String`|ビーコンタイプコード|
|beacon_id|`String`|ビーコンID|
|major|`String`|major|
|minor|`String`|minor|
|sort_no|`Number`|順序|
|attributes|`Object`|[汎用データプロパティ](#汎用データプロパティについて)|

```js
{
    code: "DB000001",
    name: "サンプルビーコン1",
    short_name: "",
    beacon_type_cd: "0001",
    beacon_id: "DB00001",
    major: null,
    minor: null,
    sort_no: 1,
    attributes: {
        beacon_type_cd_name: "iBeacon",
        add_item1: "追加項目データ１",
        add_item2: "追加項目データ２"
    }
}
```

## スポット情報オブジェクト

|プロパティ名|データ型|説明|
|---|---|---|
|code|`String`|コード|
|name|`String`|スポット名称|
|short_name|`String`|短縮名称|
|beacon|`Array`|設置ビーコン端末|
|beacon_range_for_iphone|`Number`|ビーコン検知範囲（iOS用）|
|beacon_range_for_android|`Number`|ビーコン検知範囲（Android用）|
|latitude|`String`|緯度|
|longitude|`String`|経度|
|pixel_position_x|`Number`|ピクセル位置X|
|pixel_position_y|`Number`|ピクセル位置Y|
|sort_no|`Number`|順序|
|attributes|`Object`|[汎用データプロパティ](#汎用データプロパティについて)|

```js
{
    code: "0001",
    name: "サンプルスポット１",
    short_name: "サンプルスポット１",
    beacon: ["DB000001","DB000002"],
    beacon_range_for_iphone: 60,
    beacon_range_for_android: 50,
    latitude: "34.6008842",
    longitude: "133.7656701",
    pixel_position_x: "100",
    pixel_position_y: "50",
    sort_no: 1,
    attributes: {
        beacon_name: "サンプルビーコン2,サンプルビーコン3",
        add_item1: "追加項目データ１",
        add_item2: "追加項目データ２"
    }
}
```

## ビーコン検知コンタクト情報オブジェクト

|プロパティ名|データ型|説明|
|---|---|---|
|contact_no|`String`|コンタクト番号
|contact_date|`Date`|日時
|contact_class_cd|`String`|コンタクト種別コード
|contact_class_name|`String`|コンタクト種別名称
|contact_method_class_cd|`String`|コンタクト方法種別コード
|contact_method_class_name|`String`|コンタクト方法種別名称
|beacon_id|`String`|ビーコンID
|beacon_spot_cd|`String`|ビーコンスポットコード
|remarks|`String`|備考
|rssi|`Number`|受信電波強度

``` js
{
    contact_no: "2",
    contact_date: "2017-01-24 10:36:53+0900",
    contact_class_cd: "0012",
    contact_class_cd_name: "ビーコン検知",
    contact_method_class_cd: "0008",
    contact_method_class_cd_name: "ビーコン検知",
    beacon_id: "DB000001",
    beacon_spot_cd: "0001",
    remarks: "備考です",
    rssi: 100
}
```

## クーポン情報オブジェクト

|プロパティ名|データ型|説明|
|---|---|---|
|code|`String`|コード|
|name|`String`|クーポン名称|
|image|`String`|画像|
|image_url|`String`|画像(URL)|
|possible_from_dte|`Date`|取得可能期間：開始|
|possible_to_dte|`Date`|取得可能期間：終了|
|enable_from_dte|`Date`|使用可能期間：開始|
|enable_to_dte|`Date`|使用可能期間：終了|
|point|`Number`|クーポン交換ポイント|
|sort_no|`Number`|順序|
|attributes|`Object`|[汎用データプロパティ](#汎用データプロパティについて)|

```js
{
    code: "0001",
    name: "サンプルクーポン",
    image: "30_40_2_1485114218162.png",
    image_url: "https://cloud.raku-za.jp/apps/sample/Image/users/30_40_2_1485114218162.png",
    possible_from_dte: "2017-01-01 00:00:00+0900",
    possible_to_dte: "2017-12-31 09:00:00+0900",
    enable_from_dte: "2017-01-01 00:00:00+0900",
    enable_to_dte: "2017-12-31 09:00:00+0900",
    point: 5,
    sort_no: 1,
    attributes: {
        add_item1: "追加項目データ１",
        add_item2: "追加項目データ２"
    }
}
```

## マイクーポン情報オブジェクト

|プロパティ名|データ型|説明|
|---|---|---|
|code|`String`|コード|
|coupon_cd|`String`|クーポンコード|
|coupon_name|`String`|クーポン名称|
|get_date|`Date`|クーポン発行日時|
|quantity|`Number`|数量|
|used_flg|`Boolean`|クーポン使用済フラグ|
|use_date|`Date`|クーポン使用済日時|
|coupon|`Object`|[クーポン情報オブジェクト](#クーポン情報オブジェクト)|

```js
{
    code: "5",
    coupon_cd: "0001",
    coupon_name: "サンプルクーポン",
    get_date: "2017-01-23 13:24:00+0900",
    quantity: 2,
    used_flg: true,
    use_date: "2017-01-23 14:32:00+0900",
    coupon: {
        code: "0001",
        name: "サンプルクーポン",
        image: "30_40_2_1485114218162.png",
        image_url: "https://cloud.raku-za.jp/apps/sample/Image/users/30_40_2_1485114218162.png",
        possible_from_dte: "2017-01-01 00:00:00+0900",
        possible_to_dte: "2017-12-31 09:00:00+0900",
        enable_from_dte: "2017-01-01 00:00:00+0900",
        enable_to_dte: "2017-12-31 09:00:00+0900",
        point: 5,
        sort_no: 1,
        attributes: {
            add_item1: "追加項目データ１",
            add_item2: "追加項目データ２"
        }
    }
}
```

## フィールド情報オブジェクト

|プロパティ名|データ型|説明|
|---|---|---|
|sort_no|`Number`|項目の表示順が格納されます。|
|field_name|`String`|オブジェクト項目の項目名称が格納されます。|
|label_str|`String`|オブジェクト項目の表示項目名称が格納されます。|
|display_type|`String`|オブジェクト項目の表示タイプに指定した値に該当するIDが格納されます。<br />表示タイプに該当するIDは [表示タイプ](#表示タイプ) を参照してください。|
|is_required_flg|`Boolean`|オブジェクト項目の必須入力フラグの値が格納されます。|
|read_only_flg|`Boolean`|オブジェクト項目の読取り専用フラグの値が格納されます。|
|min_length|`Date`|最大文字列|
|max_length|`Date`|読み込み専用フラグ|
|help_text|`Number`|ヘルプテキスト|
|attributes|`Object`|attributesの内容は以下の通りです。|

#### フィールド情報オブジェクトの`attributes`について

汎用データの`attribute`とは違い、以下の内容が固定で格納されます。

|プロパティ名|データ型|説明|
|---|---|---|
|master_object_id|`String`|関連オブジェクトを設定している場合、設定したオブジェクトのオブジェクトIDが格納されます。|
|master_object_label|`String`|関連オブジェクトを設定している場合、設定したオブジェクトのオブジェクト名が格納されます。|
|choose_list|`String`|オブジェクトの項目の表示タイプが「セレクトボックス」「ラジオボックス」「チェックボックス」のときに表示する内容が指定されている場合、表示内容が格納されます。<br />\r\n区切りの文字列が格納されます。|
|default_value|`String`|項目の初期値として設定した値が格納されます。|
|field_info|`String`|項目の説明として設定した値が格納されます。|
|style_txt|`String`|項目をHTMLで表示する場合に指定したCSSスタイル値が格納されます。|
|label_mult_str|`Object`|多言語として登録されている場合、各言語ごとの表示ラベル名が設定されます。|
|label_mult_group|`Object`|多言語として登録されている場合、各言語ごとのグループラベル名が設定されます。|
|help_mult_txt|`Object`|多言語として登録されている場合、各言語ごとのヘルプテキストが設定されます。|

```js
{
    "sort_no": 10,
    "field_name": "code",
    "label_str": "コード",
    "display_type": "0029",
    "read_only_flg": "0",
    "is_required_flg": true,
    "min_length": 0,
    "max_length": 10,
    "help_txt": "",
    "attributes": {
        "master_object_id": null,
        "master_object_label": null,
        "choose_list": null,
        "default_value": null,
        "field_info": null,
        "style_txt": null,
        "label_mult_str": {"ja": "コード"},
        "label_mult_group": {"ja": ""},
        "help_mult_txt": {"ja": ""}
    }
}
```

#### 表示タイプについて

表示データに指定された値に該当するIDは以下の通りです。

|ID|名称|
|---|---|
|0001|ラベル|
|0002|テキスト|
|0003|数値|
|0004|日付|
|0005|メールアドレス|
|0006|電話番号|
|0007|郵便番号|
|0008|パスワード|
|0009|ラジオボタン|
|0010|チェックボックス|
|0011|セレクトボックス|
|0012|テキストエリア(255文字以内)|
|0013|テキストエリア(255文字以上)|
|0014|テキストエリア(WISIWYJ)|
|0016|時間|
|0017|システムフィールド|
|0018|住所セット|
|0019|日時|
|0020|リンク|
|0022|グーグルマップ|
|0023|チェックボックス(ON/OFF)|
|0025|カタカナ|
|0026|アルファベット|
|0027|年月|
|0028|ログインID|
|0029|英数字|
|0030|金額|
|0031|画像|
|0032|動画|
|0033|動画再生|
|0034|URL|
|0035|日時(時分秒)|
|0036|ファイル|
|0037|多言語対応 テキスト|
|0038|多言語対応 テキストエリア(WISIWYG)|
|0039|多言語対応 動画|
|0040|多言語対応 ファイル|
|0041|多言語対応 テキストエリア(255文字以内)|
|0042|多言語対応 テキストエリア(255文字以上)|
|0043|多言語対応 画像|
|0044|多言語対応 動画再生|
|0045|多言語対応 URL|

## お気に入り情報オブジェクト

|プロパティ名|データ型|説明|
|---|---|---|
|is_favorite|`Boolean`|ユーザー自身がお気に入り登録している場合`true`|
|favorite_date|`Date`|お気に入り更新日時|

```js
{
    is_favorite: true,
    favorite_date: "2019-06-07 12:00:00+0900"
}
```

## お気に入り集計情報オブジェクト

|プロパティ名|データ型|説明|
|---|---|---|
|favorite_count|`Number`|お気に入り件数|

```js
{
    favorite_count: 3
}
```

## エラー情報オブジェクト

エラー情報オブジェクトは、`RKZClient`の各APIを呼び出した時に、エラーが発生した場合のエラー情報を格納する特別な情報オブジェクトです。

エラー処理については、 [[失敗時のコールバック関数|ErrorCallback]] を参照してください。

|プロパティ名|データ型|説明|
|---|---|---|
|status_code|`String`|ステータスコード|
|message|`String`|エラーメッセージ|

```js
{
    status_code: "CDVE0002",
    message: "Failed to start beacon detection."
}
```
