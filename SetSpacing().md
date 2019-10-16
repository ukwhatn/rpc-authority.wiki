## 概要

`margin`プロパティや`padding`プロパティなど、スペーシング空間をスタイルに追加するミックスインです。

引数に`$SpacingProperty`（必須）、`$Direction`、`$Measurement`、`$Scale`が指定できます。



## 引数

* `$SpacingProperty`（必須） - スペーシングプロパティを指定します
  * `Margin` - `margin`プロパティ
  * `Padding` - `padding`プロパティ
* `$Direction` - スペーシングプロパティの方位を指定します
  * _null_（標準値） - 全方位にスペーシング空間を追加します
  * `Top`、`Bottom`、`Left`、`Right` - 値に対応した方位にスペーシング空間を追加します
  * `Vertical` - 垂直方向にスペーシング空間を追加します
  * `Horizontal` - 水平方向にスペーシング空間を追加します
* `$Measurement` - 基準単位系（ _1_ を共通の基準とする単位）を指定します
  * `Parent`（標準値） - 親要素のフォントサイズを基準とします
  * `Root` - ルート要素のフォントサイズを基準とします
* `$Scale` - 基準単位系に対する尺度（ _0.25 ~ 4_ ）を指定します
  * `Same`（標準値） - 等倍
  * `Tiny` - _* 0.25_
  * `Small` - _* 0.5_
  * `Large` - _* 2_
  * `Huge` - _* 4_