# システム関連
|コマンド|説明|
|:--:|:--:|
|`sudo systemctl start docker`|DockerEngineの起動|
|`sudo systemctl stop docker`|DockerEngineの終了|
|`sudo systemctl enable docker`|DockerEngineの自動起動設定|
|`docker version`|Dockerの情報を表示する|
|`docker login`|Dockerレジストリにログインする|
|`docker logout`|Dockerレジストリからログアウトする|
|`docker search`|Dockerレジストリで検索する|
|`docker stats`|Dockerのリソース使用状況を表示|

# コンテナ関連
|コマンド|説明|備考|
|:--:|:--:|:--:|
|`docker container run`|Imageを用いてコンテナを実行| `docker image pull`<br>`docker container create`<br>`docker container start`<br>の一連の操作をまとめたもの|
|`docker container start`|イメージをコンテナとして開始する||
|`docker container stop`|コンテナを停止する||
|`docker container create`|Dockerイメージからコンテナを作成する||
|`docker container rm`|停止したコンテナを削除する|`docker container rm -f` 強制削除|
|`docker container exec`|実行中のコンテナ内でプログラムを実行する||
|`docker container ls`|コンテナ一覧を表示|`docker ps`と同じ<br>`docker ps -a`|
|`docker container cp`|コンテナとホスト間でファイルをコピー||
|`docker container commit`|コンテナをイメージに変換する||
|`docker container attach`|バックグラウンドで稼働しているコンテナ内に入る||

# イメージ関連
|コマンド|説明||
|:--:|:--:|:--:|
|`docker image pull`|イメージをダウンロード||
|`docker image rm`|イメージを削除する|`docker image rm -f` 強制削除|
|`docker image ls`|ダウンロードしたイメージ一覧を表示する|`docker images`|
|`docker image build`|Dockerイメージを作成する||

# ボリューム関連
|コマンド|説明|
|:--:|:--:|
|`docker volume create`|ボリュームを作成する|
|`docker volume inspect`|ボリュームの詳細情報を表示する|
|`docker volume prune`|現在マウントされていないボリュームを全て削除する|
|`docker volume rm`|ボリュームの削除|

# ネットワーク関連
|コマンド|説明|
|:--:|:--:|
|`docker network connect`|コンテナをネットワークに接続する|
|`docker network disconnect`|コンテナをネットワークから切断する|
|`docker network create`|ネットワークを作成する|
|`docker network inspect`|ネットワークの詳細を表示する|
|`docker network ls`|ネットワークの一覧を表示する|
|`docker network prune`|現在コンテナに接続されていないネットワークを全て削除する|
|`docker network rm`|ネットワークを削除する|

# オプション
|オプション|説明|備考|
|:--:|:--:|:--:|
|`-d`|バックグラウンドで起動|`--detach`|
|`-i`|コンテナにキーボードを接続する|`--interactive`|
|`-t`|特殊キーを使用可能にする|`--tty`|
|`--name コンテナ名`|コンテナの名前を指定する||
|`-p ホストのポート番号:コンテナのポート番号`|ポートを指定する|`--publish`|
|`-v ホストのディスク:コンテナのディレクトリ`|ボリュームをマウントする|`--volume`|
|`--net=ネットワーク名`|コンテナをネットワークに接続する||
|`-e 環境変数名=値`|環境変数を指定する|`--env`|
|`-help`|help||
|`-h`|ホスト名を指定してコンテナを起動する|`--hostname`|
|`--rm`|コンテナ停止時にコンテナを削除||
|`-w`|コンテナ内に入る際に指定したディレクトリで入る||

# Docker内でコマンドを実行する
```
docker exec -it コンテナ名 コマンド

// Apache自体は起動しない
docker run --name コンテナ名 -it -p 8080:80 イメージ名 コマンド
```