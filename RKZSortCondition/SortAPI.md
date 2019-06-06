# ソート条件設定API

ソート条件設定APIは以下のメソッドを提供します。

* [ascメソッド](#ascメソッド)
* [descメソッド](#descメソッド)
* [withFavorite.updateDate.ascメソッド](#withfavorite.updatedate.ascメソッド)
* [withFavorite.updateDate.descメソッド](#withfavorite.updatedate.descメソッド)
* [withFavorite.favoriteCount.ascメソッド](#withfavorite.favoritecount.ascメソッド)
* [withFavorite.favoriteCount.descメソッド](#withfavorite.favoritecount.descメソッド)

## ascメソッド

昇順でのソート条件を設定したRKZSortConditionオブジェクトを返します。

```js
RKZSortCondition.asc(columnName);
```

* **columnName**: `String` 項目名称

## descメソッド

降順でのソート条件を設定したRKZSortConditionオブジェクトを返します。

```js
RKZSortCondition.desc(columnName);
```

* **columnName**: `String` 項目名称

## withFavorite.updateDate.ascメソッド

お気に入りの更新日時の昇順でのソート条件を設定したRKZSortConditionオブジェクトを返します。

```js
RKZSortCondition.updateDate.asc();
```

## withFavorite.updateDate.descメソッド

お気に入りの更新日時の降順でのソート条件を設定したRKZSortConditionオブジェクトを返します。

```js
RKZSortCondition.updateDate.desc();
```

## withFavorite.favoriteCount.ascメソッド

お気に入り登録数の昇順でのソート条件を設定したRKZSortConditionオブジェクトを返します。

```js
RKZSortCondition.favoriteCount.asc();
```

## withFavorite.favoriteCount.descメソッド

お気に入り登録数の降順でのソート条件を設定したRKZSortConditionオブジェクトを返します。

```js
RKZSortCondition.favoriteCount.desc();
```
