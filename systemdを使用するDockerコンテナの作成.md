# systemdを使用可能なコンテナ
systemdをコンテナ内で使用するための条件として
1. /tmpディレクトリがtmpfsとしてマウントされていること(`--tmpfs /tmp`)
2. /runディレクトリがtmpfsとしてマウントされていること(`--tmpfs /run`)
3. Dockerホストの全デバイスにアクセス可能な権限を所有していること(`--privileged`)

この3つの条件を満たした上でDockerコンテナを起動するとsystemdを動かすことが可能になる

# systemdを使用したコンテナ立ち上げ用のサンプル
## docker-compose.yml
```
services:
  systemd_container:
    container_name: systemd_container
    image: systemd_container
    build: .
    tmpfs: [/tmp, /run] # /tmpと/runをtmpfsファイルシステムでマウントする
    privileged: true # 全権を付与する
    stop_signal: SIGRTMIN+3 # systemdはデフォルトのストップシグナル(SIGTERM)を無視する。SIGRTMIN+3がストップシグナルになる
```
## Dockerfile
```
FROM debian

RUN apt-get update && apt-get -y install \
	systemd && \
	rm -rf /var/lib/apt/lists/*

ENTRYPOINT ["/bin/systemd"] # ENTRYPOINTをsystemdにし、PID1のプロセスをsystemdにする。
```

# PID1問題とは


# その他のPID1問題を解決するinitプロセス
* 軽量init・・・docker-compose.ymlファイル内で`init: true`にするとPID1に軽量initプロセスが使用される
* /sbin/init・・・少し古いコンテナOS(CentOS6系など)ではinitを使う場合に/sbin/initを指定していた。新しいコンテナOSでは/sbin/initはsystemdへのシンボリックリンクとなっている。