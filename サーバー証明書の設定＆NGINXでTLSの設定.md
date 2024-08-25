# 証明書、秘密鍵の作成
1. 証明書作成時のconfigファイルを準備しておく
```
# openssl.conf
[req]
default_bits        = 2048
default_keyfile     = server.key
distinguished_name = req_distinguished_name
req_extensions      = req_ext
x509_extensions     = v3_ca
prompt = no

[req_distinguished_name]
C = JP
ST = Minato
L = Shinjuku
O = 42tokyo
OU = IT
CN = rikeda.42.fr

[ req_ext ]
subjectAltName = @alt_names

[ alt_names ]
DNS.1 = rikeda-cloud.com
DNS.2 = www.rikeda-cloud.com

[ v3_ca ]
subjectKeyIdentifier=hash
authorityKeyIdentifier=keyid:always,issuer:always
basicConstraints=CA:TRUE
keyUsage = keyCertSign, cRLSign
```

2. `openssl genrsa -out ca.key 2048` オレオレ認証局の秘密鍵を生成
3. `openssl genrsa -out server.key 2048` サーバの秘密鍵を生成
4. `openssl req -new -key server.key -out server.csr -config openssl.cnf` 証明書署名要求の作成
5. `openssl req -new -x509 -days 365 -key ca.key -out ca.crt -subj "/C=JP/ST=Tokyo/L=Minato/O=Example/OU=IT/CN=Example CA"` 認証局の証明書を生成
6. `openssl x509 -req -days 365 -in server.csr -CA ca.crt -CAkey ca.key -CAcreateserial -out server.crt -extfile openssl.cnf -extensions req_ext` サーバ証明書を生成


# nginx.confファイル内でTLSを使用するための設定
```
worker_processes  1;

events {
    worker_connections  1024;
}

http {
    include       mime.types;
    default_type  application/octet-stream;
    sendfile        on;
    keepalive_timeout  65;

    server {
        listen       443 ssl http2;
        server_name  rikeda.42.fr;
        root /var/www/html/;
        ssl_certificate /etc/nginx/certs/server.crt;
        ssl_certificate_key /etc/nginx/certs/server.key;
        ssl_protocols TLSv1.2 TLSv1.3;
        ssl_prefer_server_ciphers off;
        ssl_ciphers 'ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384:ECDHE-ECDSA-CHACHA20-POLY1305:ECDHE-RSA-CHACHA20-POLY1305:DHE-RSA-AES128-GCM-SHA256:DHE-RSA-AES256-GCM-SHA384';
        http2_max_field_size 16k;
        http2_max_header_size 16k;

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