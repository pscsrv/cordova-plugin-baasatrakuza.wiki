# 検索条件設定API

検索条件設定APIは以下のメソッドを提供します。

* [equalメソッド](#equalメソッド)
* [notEqualメソッド](#notequalメソッド)
* [inメソッド](#inメソッド)
* [notInメソッド](#notinメソッド)
* [lessThanIncludeメソッド](#lessthanincludeメソッド)
* [greaterThanIncludeメソッド](#greaterthanincludeメソッド)
* [betweenIncludeメソッド](#betweenincludeメソッド)
* [betweenExcludeメソッド](#betweenexcludeメソッド)
* [likeBeforeメソッド](#likebeforeメソッド)
* [likeAfterメソッド](#likeafterメソッド)
* [likeBothメソッド](#likebothメソッド)
* [likeOrメソッド](#likeorメソッド)
* [withFavorite.myFavoriteメソッド](#withfavorite.myfavoriteメソッド)
* [withFavorite.notMyFavoriteメソッド](#withfavorite.notmyfavoriteメソッド)
* [withFavorite.allメソッド](#withfavorite.allメソッド)
* [readedNews.alreadyReadメソッド](#readednews.alreadyreadメソッド)
* [readedNews.nonreadメソッド](#readednews.nonreadメソッド)
* [readedNews.allメソッド](#readednews.allメソッド)

## equalメソッド

一致検索条件を設定したRKZSearchConditionオブジェクトを返します。

```js
RKZSearchCondition.equal(columnName, value);
```

* **columnName**: `String` 項目名称
* **value**: `String` 条件値

    条件値の値を設定します。

## notEqualメソッド

不一致検索条件を設定したRKZSearchConditionオブジェクトを返します。

```js
RKZSearchCondition.notEqual(columnName, value);
```

* **columnName**: `String` 項目名称
* **value**: `String` 条件値

    条件値の値を設定します。

## inメソッド

要素リスト一致検索条件を設定したRKZSearchConditionオブジェクトを返します。

```js
RKZSearchCondition.in(columnName, values);
```
* **columnName**: `String` 項目名称
* **values**: `Array` 条件値(`String`)の配列

    条件値の要素リストを設定します。

## notInメソッド

要素リスト不一致検索条件を設定したRKZSearchConditionオブジェクトを返します。

```js
RKZSearchCondition.notIn(columnName, values);
```
* **columnName**: `String` 項目名称
* **values**: `Array` 条件値(`String`)の配列

    条件値の要素リストを設定します。

## lessThanIncludeメソッド

条件値以下の検索条件を設定したRKZSearchConditionオブジェクトを返します。

```js
RKZSearchCondition.lessThanInclude(columnName, value);
```

* **columnName**: `String` 項目名称
* **value**: `String` 条件値

    条件の値を設定します。

## greaterThanIncludeメソッド

条件値以上の検索条件を設定したRKZSearchConditionオブジェクトを返します。

```js
RKZSearchCondition.greaterThanInclude(columnName, value);
```

* **columnName**: `String` 項目名称
* **value**: `String` 条件値

    条件の値を設定します。

## betweenIncludeメソッド

範囲検索条件を設定したRKZSearchConditionオブジェクトを返します。

:warning:条件値を含んだ範囲検索条件が設定されます。

```js
RKZSearchCondition.betweenInclude(columnName, values);
```
* **columnName**: `String` 項目名称
* **values**: `Array` 条件値(`String`)の配列

    範囲指定最小値と範囲指定最大値を設定します。

## betweenExcludeメソッド

範囲検索条件を設定したRKZSearchConditionオブジェクトを返します。

:warning:条件値を含まない範囲検索条件が設定されます。

```js
RKZSearchCondition.betweenExclude(columnName, values);
```

* **columnName**: `String` 項目名称
* **values**: `Array` 条件値(`String`)の配列

    範囲指定最小値と範囲指定最大値を設定します。

## likeBeforeメソッド

前方一致検索条件を設定したRKZSearchConditionオブジェクトを返します。

```js
RKZSearchCondition.likeBefore(columnName, value);
```

* **columnName**: `String` 項目名称
* **value**: `String` 条件値

    条件に指定する値を設定します。

    :warning: ワイルドカードを含めないでください。

## likeAfterメソッド

後方一致検索条件を設定したRKZSearchConditionオブジェクトを返します。

```js
RKZSearchCondition.likeAfter(columnName, value);
```

* **columnName**: `String` 項目名称
* **value**: `String` 条件値

    条件の値を設定します。

    :warning: ワイルドカードを含めないでください。

## likeBothメソッド

中間一致検索条件を設定したRKZSearchConditionオブジェクトを返します。

```js
RKZSearchCondition.likeBoth(columnName, value);
```

* **columnName**: `String` 項目名称
* **value**: `String` 条件値

    条件の値を設定します。

    :warning: ワイルドカードを含めないでください。

## likeOrメソッド

チェックボックス項目の要素リスト一致検索条件を設定したRKZSearchConditionオブジェクトを返します。

:warning: 表示タイプにチェックボックスを指定した項目専用です。その他の表示タイプでは使用しないでください。

```js
RKZSearchCondition.likeOr(columnName, values);
```

* **columnName**: `String` 項目名称
* **values**: `Array` 条件値(`String`)の配列

    条件値の要素リストを設定します。

## withFavorite.myFavoriteメソッド

お気に入り情報を取得する条件を設定したRKZSearchConditionオブジェクトを返します。
[getDataList](DataAPI#getdatalistメソッド), [getPaginateDataList](DataAPI#getpaginatedatalistメソッド)にて指定できます。

```js
RKZSearchCondition.withFavorite.myFavoriteOnly();
```

## withFavorite.notMyFavoriteメソッド

お気に入り以外の情報を取得する条件を設定したRKZSearchConditionオブジェクトを返します。
[getDataList](DataAPI#getdatalistメソッド), [getPaginateDataList](DataAPI#getpaginatedatalistメソッド)にて指定できます。

```js
RKZSearchCondition.withFavorite.notMyFavorite();
```

## withFavorite.allメソッド

全てのお気に入り情報を取得する条件を設定したRKZSearchConditionオブジェクトを返します。
[getDataList](DataAPI#getdatalistメソッド), [getPaginateDataList](DataAPI#getpaginatedatalistメソッド)にて指定できます。

```js
RKZSearchCondition.withFavorite.all();
```

## readedNews.alreadyReadメソッド

お知らせ既読情報を取得する条件を設定したRKZSearchConditionオブジェクトを返します。

```js
RKZSearchCondition.readedNews.alreadyRead();
```

## readedNews.nonreadメソッド

お知らせ未読情報を取得する条件を設定したRKZSearchConditionオブジェクトを返します。

```js
RKZSearchCondition.readedNews.nonread();
```

## readedNews.allメソッド

全てのお知らせ情報を取得する条件を設定したRKZSearchConditionオブジェクトを返します。

```js
RKZSearchCondition.readedNews.all();
```
