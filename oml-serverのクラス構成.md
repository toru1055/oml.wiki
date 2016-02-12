# handler

# server

# admin

# input
## Feature
### Fields
* String idx
* Double val

### Methods

# parser
## FeatureParser<Interface>
* 入力されたテキストから特徴ベクトルを生成するパーサー
* pluginで様々なパーサーを追加できるようにする

### Method
* Array<Feature> parse(String s)

## FeatureParserMA

## FeatureParserLibSVM

# model

# ml