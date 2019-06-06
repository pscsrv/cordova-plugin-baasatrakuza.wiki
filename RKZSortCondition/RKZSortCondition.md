# RKZSortConditionクラス

各種情報の取得APIで指定するソート条件を設定・操作するオブジェクトです。

APIでのソート条件の指定は、ソート条件設定メソッドで返されるRKZSortConditionオブジェクトを指定します。

配列で複数のソート条件を設定した場合、配列の先頭から優先順位が決定されます。

```js
var sortCondition = [
    RKZSortCondition.asc("name"),
    RKZSortCondition.desc("code"),
];
```

RKZSortConditionクラスは以下のメソッドを提供します。

|API|概要|
|:-:|:-|
| [ソート条件設定API](SortAPI) |データを取得する時の並び順を指定するためのメソッドを提供します。<br /><br /><p>[ascメソッド](SortAPI#ascメソッド)<br />[descメソッド](SortAPI#descメソッド)<br />[withFavoriteメソッド](SortAPI#withfavoriteメソッド)
</p>|
