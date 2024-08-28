# 証明書、秘密鍵の作成
1. 証明書作成時のconfigファイルを準備しておく
```
[req]                                        // openssl reqコマンド実行時に参照される設定を定義
default_bits        = 2048                   // 証明書の鍵の長さ。RSA鍵を使用
default_keyfile     = server.key             // 生成される秘密鍵の名前
distinguished_name = req_distinguished_name  // prompt=no(非対話形式)の場合のpolicy情報を定義するブロックを指定
req_extensions      = req_ext                // CSRに追加する拡張情報を定義するブロックを指定
x509_extensions     = v3_ca                  // CRTに含めたい拡張情報を定義するブロックを指定
prompt = no                                  // 対話形式で実行するか

[req_distinguished_name]    // 証明書の識別名フィールド
C = JP                      // 国コード
ST = Tokyo                  // 都道府県
L = Shinjuku                // 市区町村
O = 42tokyo                 // 組織名
OU = IT                     // 部署名
CN = rikeda.42.fr           // 証明書のホスト名またはドメイン名

[ req_ext ]                  // CSRに含める拡張情報
subjectAltName = @alt_names  // 代替名のリストを定義するエントリを指定

[ alt_names ]
DNS.1 = rikeda.42.fr
DNS.2 = bonus.rikeda.42.fr

[ v3_ca ]                                           // CA証明書に必要な拡張情報
subjectKeyIdentifier=hash                           // 証明書の主体キー識別子として、キーのハッシュ値を使用
authorityKeyIdentifier=keyid:always,issuer:always   // 証明書チェーンの検証に使用
basicConstraints=CA:TRUE                            // 証明書がCA証明書であり、他の証明書を発行する権限を持つことを示す
keyUsage = keyCertSign, cRLSign                     // 証明書の署名、証明書執行リストの署名に使用可能であることを示す
```

2. `openssl genrsa -out ca.key 2048` オレオレ認証局の秘密鍵を生成
3. `openssl genrsa -out server.key 2048` サーバの秘密鍵を生成
4. `openssl req -new -key server.key -out server.csr -config openssl.cnf` 証明書署名要求の作成
5. `openssl req -new -x509 -days 365 -key ca.key -out ca.crt -subj "/C=JP/ST=Tokyo/L=Minato/O=Example/OU=IT/CN=Example CA"` 認証局の証明書を生成
6. `openssl x509 -req -days 365 -in server.csr -CA ca.crt -CAkey ca.key -CAcreateserial -out server.crt -extfile openssl.cnf -extensions req_ext` サーバ証明書を生成

# HTTPS通信に置けるTLS通信フロー
```
1. Client -> Server [ブラウザ等でhttps通信を開始]
2. Client <- Server [サーバ証明書を送信]
3. Client -> CA     [サーバ証明書を発行した認証局が適切かをルート認証局から再帰的に確認する]
4. Client <- CA     [サーバ証明書を発行した認証局の公開鍵を用いてサーバ証明書を複号する]
5. Client -> Server [Client側で共通鍵を生成し、サーバ証明書内に含まれるサーバの公開鍵で共通鍵を暗号化して送信]
6. Server           [サーバの秘密鍵で暗号化された共通鍵を複号]
7. Client -> Server [共通鍵でペイロードを暗号化しリクエスト]
8. Client <- Server [共通鍵でペイロードを暗号化しレスポンス]
以降、一定時間コネクションが維持される
```
生成した[server.key, server.crt, server.csr ca.key, ca.crt]の使い道
* server.key・・・工程6
* server.crt・・・工程2・5
* server.csr・・・認証局へのサーバ証明書発行申請時に使用される
* ca.key・・・・・認証局の証明書作成時
* ca.crt・・・・・工程3・4

# NGINXでのTLSの設定
```
worker_processes  1;

events {
    worker_connections  1024;
}

http {
    include       mime.types;                # ファイル拡張子に応じた適切なMIMEタイプを設定
    default_type  application/octet-stream;  # MIMEタイプが特定されない場合にapplication/octet-streamに設定
    sendfile        on;                      # OSのsendfileシステムコールを使ってファイルを送信
    keepalive_timeout  65;

    server {
        listen       443 ssl http2;                      # サーバーがSSL/TLS(HTTPS)でポート443をリッスンし、HTTP/2プロトコルを使用
        server_name  rikeda.42.fr;
        root /var/www/html/;
        ssl_certificate /etc/nginx/certs/server.crt;     # SSL/TLS証明書のパスを指定。HTTPS接続で証明書が使用される
        ssl_certificate_key /etc/nginx/certs/server.key; # SSL/TLS証明書に対応する秘密鍵のパスを指定
        ssl_protocols TLSv1.2 TLSv1.3;                   # SSL/TLSプロトコルを指定
        ssl_prefer_server_ciphers off;                   # クライアントが提示した暗号スイートを優先する設定。onにするとサーバー側を優先

        # 使用する暗号スイートのリストを設定
        ssl_ciphers 'ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384:ECDHE-ECDSA-CHACHA20-POLY1305:ECDHE-RSA-CHACHA20-POLY1305:DHE-RSA-AES128-GCM-SHA256:DHE-RSA-AES256-GCM-SHA384';

        http2_max_field_size 16k;                        # HTTP/2のリクエストヘッダーのフィールドの最大サイズを設定
        http2_max_header_size 16k;                       # HTTP/2のリクエストヘッダー全体の最大サイズを16KBに設定

        location / {
            index index.html;
        }
    }
}
```
# Chromeに証明書をインストール
1. `sudo cp server.crt ca.crt /etc/pki/ca-trust/source/anchors/` 証明書を適切なディレクトリに配置
2. `sudo update-ca-trust` 証明書の設定を更新
3. Chromeの`chrome://settings/certificates` にアクセスし、server.crtファイルとca.crtファイルを登録する

# Links
* [認証局を使用した証明書の発行フロー](https://musicscience37.gitlab.io/til/security_network/openssl/sample_tls_cert.html)
* [SSL/TLS](https://www.infraexpert.com/study/security7.html)