# Dockerのネットワーク概要
* Dockerをインストールした時点で下記のような3つのネットワークが作成される
```
$ docker network ls

NETWORK ID     NAME                            DRIVER    SCOPE

// コンテナは仮想ブリッジを介し、IPアドレスを使って相互に通信可能
// コンテナは互いに名前解決可能
// コンテナが外部にアクセスする際、bridgeネットワークを通じてNATを行い、逆に外部からコンテナにアクセスする際、ポートフォワーディングを行う
// bridgeネットワークは、コンテナ間の通信をホストのネットワークから隔離する
2dfec87e745d   bridge                          bridge    local
38e9a54b2093   host                            host      local // ホストのネットワークスタックを直接使用。同じIPアドレス・ポートを共有
04017df4a8d6   none                            null      local // ネットワークから隔離された環境が必要な場合に使用
```
* Dockerをインストールした環境には`docker0`と表示されるbridgeネットワークが作成される
* `--net=<ネットワーク名>`オプションを指定しない限り、bridgeネットワークにコンテナが接続される
* ホスト上で`ifconfig | grep docker0`を実行するとホストネットワークの一部としてデフォルトネットワークブリッジが存在することがわかる
* `docker network inspect bridge`コマンドにより、ホスト上の全てのデフォルトネットワークブリッジを表示できる
* DockerEngineは自動的にネットワーク上にSubnetとGatewayを作成する
* `docker run`コマンドは起動するコンテナに対して自動的にbridgeネットワークを割り当てる(--netで指定されていない限り)
* ユーザ定義のブリッジ・ネットワークやオーバレイ・ネットワークを作成可能

# Links
* [Docker公式ドキュメント](https://docs.docker.jp/v1.10/engine/userguide/networking/dockernetworks.html)
* [Dockerのネットワークの仕組み](https://qiita.com/ymktmk/items/0234e54abd16d3a4f029)
* [Dockerの内部ネットワーク構造を紐解いてみる](https://qiita.com/maplejava/items/a70ef1a4e62b73085aa1)