## handlerパッケージ

## serverパッケージ

## adminパッケージ

## inputパッケージ
### `Feature <Class>`
* Fields
 * String idx
 * Double val

* Methods

## parserパッケージ
### `FeatureParser <Interface>`
* 入力されたテキストから特徴ベクトルを生成するパーサー
* pluginで様々なパーサーを追加できるようにする

* Method
 * `Array<Feature> parse(String s)`

### `FeatureParserMA <Class>`

### `FeatureParserLibSVM <Class>`

## modelパッケージ

## mlパッケージ