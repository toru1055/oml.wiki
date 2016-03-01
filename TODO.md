1. ServerExecutor実装(done)
2. BatchServiceの細かいプロトコルを定義
 * 各通信で、正常時・異常時の挙動を決める
 * テストもそれに合わせて細かく書く
4. oml-commonリポジトリに切り出す
 * ioパッケージ全般：多少改修が必要
 * ポート番号などのconf
3. OmlClientクラスの外部設計
 * public static OmlClient createConnection(String host, int port)
 * public OmlClient(String host, int port)
 * public boolean configure(int modelId, String parserType) //labelModeを読み込み
 * public boolean checkLabelMode(int labelMode)
 * public boolean train(Label label, String features)
 * public Label predict(String features)