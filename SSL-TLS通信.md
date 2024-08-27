# openssl.confの中身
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
ST = Minato                 // 都道府県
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

# Links
* [認証局を使用した証明書の発行フロー](https://musicscience37.gitlab.io/til/security_network/openssl/sample_tls_cert.html)