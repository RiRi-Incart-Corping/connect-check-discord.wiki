# Wikiへようこそ
## 使い方
### GoogleAppsScriptの設定
Googleスプレットシートなどから拡張機能→GoogleAppsScriptを選択
拡張機能が.gsの状態でmain.gsを貼り付ける
### セットアップ
WebhooksのURLをソースコードのコメントに沿った形式で記入します。
お好みで切断、接続時の送信内容も変えてください。
### 試験実行
関数を**checkTargetServerStatusAndNotify**にした状態で実行します。
※もしもエラーになる場合GitHUBにて報告してください（メールでの回答または送信は受け付けておりません）
### 定期実行
定期的に実行するためにメニューからトリガーでお好みの時間を指定して関数checkTargetServerStatusAndNotifyで保存