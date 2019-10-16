## 概要

タイポグラフィに関するプロパティを一括設定するミックスインです。

引数に`$Measurement`、`$FontFamily`、`$FontLevel`、`$FontWeight`、`$LineHeight`が指定できます。

## 引数

* `$Measurement` - 基準単位系（ _1_ を共通の基準とする単位）を指定します
  * `Parent`（標準値） - 親要素のフォントサイズを基準とします
  * `Root` - ルート要素のフォントサイズを基準とします
* `$FontFamily` - 書体を指定します
  * `SansSerif`（標準値） - サンセリフ
  * `Serif` - セリフ
  * `Mono` - 等幅
* `$FontLevel` - 17段階の尺度レベルを指定します
  * _0 ~ 16_ - _0 ~ 4_ までの倍率があり、 _1_ から順に倍率が _0.25_ ずつ増加します（標準値は _4_ で等倍）
* `$FontWeight` - `font-weight`を指定します
  * `Thin`、`Small`、`Regular`、`Medium`、`Bold`、`Black` - 順に _100, 300, 400, 500, 700, 900_ が指定されます（標準値は`Regular`）
* `$LineHeight` - 行空間高さを指定します
  * `Same`（標準値） - 主にインターフェース用（ _1_ ）
  * `Heading` - 見出し用（ _1.25_ ）
  * `Paragraph` - 段落・本分用（ _1.5_ ）