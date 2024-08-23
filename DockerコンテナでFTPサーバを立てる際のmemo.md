# アクティブモード
```
Client -> 21:21 -> FTP(Client側から制御用コネクションを確立)
Client -> 21:21 -> FTP(Clientが接続を待ち受けるポート番号(10000)を通知する)
Client <- 10000:10000 <- FTP(通知されたポートに対してFTP側からデータ転送用コネクションを確立(コンテナ内からコンテナ外に対してのコネクションはポートを開かなくてよい)。FTPサーバ側はデフォルトで20番ポートを使用)
```

# パッシブモード
```
Client -> 21:21 -> FTP(Client側から制御用コネクションを確立)
Client -> 21:21 -> FTP(PASVコマンドを送信)
Client <- 21:21 <- FTP(FTPが接続を待ち受けるポート番号(10001)を通知する)
Client -> 10001:10001 -> FTP(Client側からデータ転送用のコネクションを確立)
```

# ftp localhostでの挙動
* vsftpdはサーバの外部IPアドレスまたは内部のDockerコンテナのIPアドレスを使用してパッシブモードの接続を確立する。<br>ホストのlocalhost（127.0.0.1）を指定して接続した場合<br>サーバが異なるIPアドレス（例えば、コンテナの内部IPアドレス）をクライアントに通知してしまうと、ホストからの接続がうまくいかなくなる。

# Links
[FTPのpassiveモード(PASVモード)とは何ですか？](https://www.rtpro.yamaha.co.jp/RT/FAQ/TCPIP/ftp-passive-mode.html)