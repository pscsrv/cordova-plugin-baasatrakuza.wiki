# ソート条件設定API

ソート条件設定APIは以下のメソッドを提供します。

* [ascメソッド](#ascメソッド)
* [descメソッド](#descメソッド)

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
