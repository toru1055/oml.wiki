## handlerパッケージ

## serverパッケージ

## adminパッケージ

## inputパッケージ
### Feature < Class >
* methods
 * static FeatureParser getParser(String parserType)

### Label < Interface >
* methods
 * void parse(String labelText)

### BinaryClassLabel < Class >
（２クラス分類用）

### MultiClassLabel < Class >
（多クラス分類用）

### ScoreLabel < Class >
（回帰用）

## parserパッケージ
### FeatureParser < Interface >
入力されたテキストから特徴ベクトルを生成するパーサー

pluginで様々なパーサーを追加できるようにする

* methods
 * Array< Feature > parse(String s)

### FeatureParserMA < Class >

### FeatureParserLibSVM < Class >

## modelパッケージ

## mlパッケージ