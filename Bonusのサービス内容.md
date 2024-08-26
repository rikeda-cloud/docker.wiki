# adminer
* データベース管理ツール。Mysql・MariaDB・Oracle・Sqliteなどの主要なDBMSをサポートしている
* phpファイル１つのみで動作するため、立ち上げが容易で動作が高速

# vsftpd
* ファイル転送プロトコル(FTP)に則った高速でセキュリティに優れたFTPサーバ製品。多くのLinuxデストロのデフォルトのFTPサーバ
* LinuxのPAM(Pluggable Authentication Modules)を使って認証する(PAMは/etc/passwd、これを暗号化した/etc/shadowなどの情報を元に認証する方法)

# redis
* DBMS。Key・Valueストア型のNoSQLに分類。インメモリのデータベース(ディスクへの保存も可能)なのでRDBMSに比べて高速
* Webサイトのセッション管理やWebパフォーマンス向上のためのキャッシュとして利用される

# Rust
* C/C++に代わるシステムプログラミング言語

# prometheus&exporter
* exporterとは監視対象のサーバ上で稼働させ、テキスト形式でリソース情報を公開するAPIを提供するソフトウェア
* prometheusとはプル型(prometheus側がexporterが提供するAPIを叩いて情報を取得する)のリソース監視ソフトウェア
* NGINXを監視対象するためにnginx-prometheus-exporterを使用したが、監視対象が違えばまた違うexporterを用いる
* prometheus自体にGUIのグラフィカルツールが存在
* alert機能有り

# grafana
* ログ・データ可視化ツール
* Prometheus・InfluxDB・MySQLなどさまざまなデータベースに対応
* ダッシュボードに統合された図表とグラフによってデータを確認できる
* alert機能有り

# k6
* 負荷テストツール。実行環境はgolang
* javascriptを用いてテストシナリオを記述可能
* ユーザー数や実行時間などを細かく指定可能