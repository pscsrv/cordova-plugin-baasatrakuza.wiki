# RKZSearchConditionクラス

各種情報の取得APIで指定する検索条件を設定・操作するオブジェクトです。

APIでの検索条件の指定は、各種の検索条件設定メソッドで返されるRKZSearchConditionオブジェクトを指定します。

配列で複数の検索条件を設定した場合、AND条件の指定となります。

```js
var searchCondition = [
    RKZSearchCondition.in("code", ["0001", "0003"]),
    RKZSearchCondition.likeBefore("name", "サンプル"),
];
```

RKZSearchConditionクラスは以下のメソッドを提供します。

|API|概要|
|:-:|:-|
| [検索条件設定API](SearchAPI) |データを取得する時の条件を指定するためのメソッドを提供します。<br /><br /><p>[equalメソッド](SearchAPI#equalメソッド)<br />[notEqualメソッド](SearchAPI#notequalメソッド)<br />[inメソッド](SearchAPI#inメソッド)<br />[notInメソッド](SearchAPI#notinメソッド)<br />[lessThanIncludeメソッド](SearchAPI#lessthanincludeメソッド)<br />[greaterThanIncludeメソッド](SearchAPI#greaterthanincludeメソッド)<br />[betweenIncludeメソッド](SearchAPI#betweenincludeメソッド)<br />[betweenExcludeメソッド](SearchAPI#betweenexcludeメソッド)<br />[likeBeforeメソッド](SearchAPI#likebeforeメソッド)<br />[likeAfterメソッド](SearchAPI#likeafterメソッド)<br />[likeBothメソッド](SearchAPI#likebothメソッド)<br />[likeOrメソッド](SearchAPI#likeorメソッド)<br />[withfavoriteメソッド](SearchAPI#withFavoriteメソッド)<br />[readedNewsメソッド](SearchAPI#readednewsメソッド)</p>|
