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

# Links
[FTPのpassiveモード(PASVモード)とは何ですか？](https://www.rtpro.yamaha.co.jp/RT/FAQ/TCPIP/ftp-passive-mode.html)