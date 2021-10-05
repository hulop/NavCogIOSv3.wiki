## サーバーリスト決定手順

1. App Documentsディレクトリのserverlist.json があったらJSONファイルのリストを表示して終了
2. serverlist = "https://hulop.github.io/serverlist.json"
3. メインバンドルのserverlist.txtがあったら、ファイルの最初の行でserverlistを上書き
4. App Documentsディレクトリのserverlist.txtがあったら、ファイルの最初の行でserverlistを上書き
5. serverlistにあるJSONファイルのリストを表示
6. URLのリクエストが失敗したら、Retry画面を表示