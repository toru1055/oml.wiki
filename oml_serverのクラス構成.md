## serviceパッケージ
* １スレッドの処理. Runnableを実装する
* 接続済みソケットで生成されるサービス実行スレッド

### BatchService < AbstractClass >
* 概要
 * １回の接続で複数の命令を実行する
 * 終了判定を入れる
* fileds
 * Socket socket
 * Learner learner
 * FeatureParser featureParser
* methods
 * public BatchService(Socket socket)
 * public void run
 * * バッチ処理における入出力などの共通処理。終了判定とか。
 * * モデルIDの読み取りやFeatureParserもここでやる。
 * String execLine(String line)
 * * jsonを受け取って、jsonで返す 
 * * json: {"label" => "true", "features" => "1:0.1 2:0.5 3:0.7"}
 * * 子クラスの処理に必要なFieldを、json objectから読み取って埋める
 * abstract Label exec(Label label, List<Feature> features): 子クラスで特有の処理を実装する

### TrainBatchService < Class >
* methods
 * Label exec(Label label, List<Feature> features): Learner.trainを呼び出す
 * * return null

### PredictBatchService < Class >
 * Label exec(Label label, List<Feature> features): Learner.predictを呼び出す

### OnlineService < AbstractClass >

### TrainOnlineService < Class >

### PredictOnlineService < Class >

## adminパッケージ
### ServiceRunner < Class >
* 概要
 * ソケット接続しサービス実行スレッドを生成するプロセス
 * 指定されたモードでプロセスを起動する
* [参考:elrec](https://github.com/toru1055/elrec/blob/master/src/main/java/jp/thotta/elrec/common/AbstractServer.java)
* コマンド例
 * `$ oml-server run train batch`
 * `$ oml-server run predict online`

### ModelCreator < Class >
* 概要
 * mainを含むモデル作成を実行するクラス
 * `$ oml-server create binary sgd`

### PathManager < Class >
* methods
 * public static void init: ディレクトリ作成などの初期化
 * public static String modelFile(String modelId): モデルファイル名を取得
 * public static String attributesFile(String modelId): 属性ファイル名を取得

## ioパッケージ
### InputConfig < Class >
* fields
 * Integer modelId
 * String parser
* methods
 * public Learner createLearner
 * public FeatureParser createParser

### IOData < Class >
* fields
 * String label
 * String features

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

### LabelFactory < Class >
* fields
 * static int BINARY_MODE, MULTI_MODE, SCORE_MODE
* methods
 * static Label createLabel(int labelMode)
 * static Label createLabel(String labelMode)

### BinaryClassLabel < Class >
* 概要
 * ２クラス分類用のラベル
* fields
 * Boolean label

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

## mlパッケージ
### LearnerFactory < Class >
* fields
 * static int SGD_TYPE = 1
 * static int PA1_TYPE = 2
* methods
 * static Learner createLearner(String labelMode, String learnerType)
 * static Learner readLearner(int modelId)

### Learner < Interface >
* methods
 * void train(Label label, Array< Feature > features)
 * Label predict(Array< Feature > features)
 * Double scoring(Array< Feature > features)
 * void save()
 * Label createLabelInstance()

### BaseLearner < AbstractClass >
* fields
 * int labelMode
 * int modelId
 * int learnerType
* methods
 * void saveAttributes()
 * abstract void saveModel()

### BaseBinaryClassifier < AbstractClass >
* methods
 * void saveModel()

### BinaryClassierSGD < Class >

### MultiClassierPA1 < Class >