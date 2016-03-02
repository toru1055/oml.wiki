メッセージに使う文字列は、基本oml-commonライブラリのconfに配備しておく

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
15. Clientは、処理してほしいインスタンス(IOData)を送る
16. Serverは、受け取ったインスタンスを処理し、結果データ(IOData)を返す
17. うけとる