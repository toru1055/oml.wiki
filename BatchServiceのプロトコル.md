メッセージに使う文字列は、基本oml-commonライブラリのconfに配備しておく

※jsonでオブジェクトを受け渡すか、一行ずつ文字列を受け渡すかを考える

1. Socket接続
2. Clientから想定した接続先サービス名を送る
 * `service_name:train_batch`
 * `service_name:predict_batch`
 * `service_name:train_online`
 * `service_name:predict_online`
3. Serverでサービス名を受け取り正誤判定。判定結果をClientに送る
 * `service_name_status:ok`
 * `service_name_status:ng`
4. Clientで正誤判定結果を受け取る（OmlClient.createConnectionでここまでやる）
5. Clientから利用したいmodelIdを送る
 * `model_id:3`
6. ServerでmodelIdが利用可能かを判定し、結果を返す
 * `model_status:ok`
 * `model_status:ng`
7. ClientはmodelId利用可否判定結果を受け取る
8. Clientから利用したいparserTypeを送る
 * `parser_type:ma`
 * `parser_type:libsvm`
9. ServerでparserTypeが利用可能かを判定し、結果を返す
 * `parser_status:ok`
 * `parser_status:ng`
10. ClientはparserType利用可否判定結果を受け取る
11. Clientから、labelModeの取得要求を送る
 * `label_mode_request`
12. Serverは、labelModeを返す
 * `label_mode:binary`
 * `label_mode:multi`
 * `label_mode:score`
13. Clientは、labelModeを受け取る（configureでここまでやる）
14. Clientは、想定したlabelModeと受け取ったlabelModeが一致していることを確認する（checkLabelMode）
15. OmlClient.train
 * Clientは、学習データのラベルを送る: `label¥ttrue`
 * Serverは、学習データのラベルを受け取る
 * Clientは、学習データのfeatureを送る: `features¥t〜〜〜〜〜〜`
 * Serverは、学習データのfeatureを受け取る
 * Serverは、学習処理を実施し、結果メッセージを返す: `train_status:ok`
 * Clientは、結果メッセージを受け取る
16. OmlClient.predict
 * Clientは、予測対象データのfeatureを送る: `features¥t〜〜〜〜〜〜〜〜`
 * Serverは、予測対象データを受け取り推定し、結果ラベルを返す: `label¥tfalse`
 * Clientは、結果ラベルを受け取る
17. Clientからsocketをクローズする
18. ServerはInputReaderからのreadが終了したことを確認してサービス終了処理をする