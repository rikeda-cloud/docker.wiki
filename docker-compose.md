# docker composeのコマンド一覧
|名前|説明|
|:--:|:--:|
|up|コンテナを作成、起動する|
|down|コンテナとネットワーク停止および削除|
|ps|コンテナ一覧を表示|
|config|定義ファイルの確認と表示|
|port|ポートの割り当てを表示|
|logs|コンテナの出力を表示|
|start|コンテナを開始|
|stop|コンテナを停止|
|kill|コンテナを強制停止|
|exec|コマンドを実行|
|run|コンテナを実行|
|create|コンテナを作成|
|restart|コンテナを再起動|
|pause|コンテナを一時停止|
|unpause|コンテナを再開|
|rm|停止中のコンテナを削除|
|build|コンテナ用のイメージを構築または再構築|
|pull|コンテナ用のイメージをダウンロード|
|events|コンテナからリアルタイムにイベントを受信|
|help|help|

# docker-compose.ymlの設定項目
## 大項目
|名前|説明|
|:--:|:--:|
|services|コンテナ関連の定義|
|networks|ネットワーク関連の定義|
|volumes|ボリューム関連の定義|

## 定義
|名前|説明|備考|
|:--:|:--:|:--:|
|image|利用するイメージを指定||
|networks|接続するネットワークを指定|--net|
|volumes|マウントを設定|-v|
|ports|ポートのマッピングを設定|-p|
|environment|環境変数を設定|-e|
|depends_on|別のサービスに依存することを明示||
|restart|コンテナが停止した時の挙動を設定||
|command|起動時の規定のコマンドを上書き|コマンド引数|
|container_name|起動するコンテナ名を明示的に指定|--name|
|dns|カスタムDNSサーバを明示的に設定|--dns|
|env_file|環境設定情報を書いたファイルを読み込む||
|entrypoint|起動時のENTRYPOINTを上書き|--entrypoint|
|external_links|外部リンクを設定|--link|
|extra_hosts|外部ホストのIPアドレスを明示的に設定|--add-host|
|logging|ログ出力先を設定|--log-driver|
|network_mode|ネットワークモードを設定|--network|

## restart
|名前|説明|
|:--:|:--:|
|no|何もしない|
|always|必ず再起動する|
|on-failure|プロセスが０以外のステータスで終了した際に再起動する|
|unless-stopped|停止していた時は再起動せず、それ以外は再起動する|