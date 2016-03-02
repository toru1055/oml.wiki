メッセージに使う文字列は、基本oml-commonライブラリのconfに配備しておく

※jsonでオブジェクトを受け渡すか、一行ずつ文字列を受け渡すかを考える

1. Socket接続
2. Clientから想定した接続先サービス名を送る
3. Serverでサービス名を受け取り正誤判定。判定結果をClientに送る
4. Clientで正誤判定結果を受け取る（OmlClient.createConnectionでここまでやる）
5. Clientから利用したいmodelIdを送る
6. ServerでmodelIdが利用可能かを判定し、結果を返す
7. ClientはmodelId利用可否判定結果を受け取る
8. Clientから利用したいparserTypeを送る
9. ServerでparserTypeが利用可能かを判定し、結果を返す
10. ClientはparserType利用可否判定結果を受け取る
11. Clientから、labelModeの取得要求を送る
12. Serverは、labelModeを返す
13. Clientは、labelModeを受け取る（configureでここまでやる）
14. Clientは、想定したlabelModeと受け取ったlabelModeが一致していることを確認する（checkLabelMode）
15. OmlClient.train
 * Clientは、学習データ(IOData)を送る
 * Serverは、学習データを受け取り学習し、結果メッセージを返す
 * Clientは、結果メッセージを受け取る
16. OmlClient.predict
 * Clientは、予測対象データ(IOData)を送る
 * Serverは、予測対象データを受け取り推定し、結果（Label）を返す
 * Clientは、結果（Label）を受け取る
17. Clientからsocketをクローズする
18. ServerはInputReaderからのreadが終了したことを確認してサービス終了処理をする