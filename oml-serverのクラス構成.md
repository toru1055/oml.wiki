## handlerパッケージ

## serverパッケージ

## adminパッケージ

## inputパッケージ
### Feature < Class >
* fields
 * static int HASH_SIZE = 2^24
 * String k
 * Double v
* methods
 * String hashKey()
 * String getKey()

### Label < Interface >
* methods
 * void parse(String labelText)

### BinaryClassLabel < Class >
* 概要
 * ２クラス分類用のラベル
* fields
 * String label

### MultiClassLabel < Class >
* 概要
 * 多クラス分類用のラベル
* fields
 * String label

### ScoreLabel < Class >
* 概要
 * 回帰用のラベル
* fields
 * Double score

## parserパッケージ
### FeatureParser < Interface >
* 概要
 * 入力されたテキストから特徴ベクトルを生成するパーサー
 * pluginで様々なパーサーを追加できるようにする
* methods
 * Array< Feature > parse(String s)

### FeatureParserFactory < Class >
* 概要
 * Typeに合わせてParserの生成
* methods
 * static FeatureParser getParser(String parserType)

### FeatureParserBinaryMA < Class > implements FeatureParser
* 概要
 * 形態素解析して、カテゴリカルな特徴量に変換する

### FeatureParserLibSVM < Class > implements FeatureParser
* 概要
 * LibSVMフォーマットのパーサー

## modelパッケージ
### Model < Interface >
* fields
 * int labelType
 * int learnerType
 * int modelId
* methods
 * void save(Learner l)
 * Learner makeLearner()
 * Label getLabel()

### ModelFactory < Class >
* methods
 * static Model create(int labelType, int learnerType)
 * static Model read(int modelId)

### ModelBinaryClass < Class > implements Model

### ModelMultiClass < Class > implements Model

### ModelRegression < Class > implements Model

## mlパッケージ