# PID1問題とは
* DockerのENTRYPOINTまたはCMDにアプリケーションを指定した場合そのプロセスはPID1として稼働する
* PID1問題への対策がされていない場合、不都合が起こる可能性がある(シグナルハンドラが機能しないこと、ゾンビプロセス・孤児プロセスが発生してもCleanUpされないこと)
* PID1がinit系プロセスの場合、孫プロセスが稼働中に親プロセスが終了した場合、PID1のinitプロセスが孤児となった孫プロセスをCleanUpするが、PID1問題への対策をしていないプロセスの場合、孫プロセスが残りつづける
* PID1がinit系や明示的にストップシグナルへのハンドリングを実装しているプロセスの場合、ホスト側からストップシグナルが送信されると停止するが、IPD1問題への対策をしていないプロセスの場合、ストップシグナルを無視するため、正常なプロセスの終了が実行されない
* 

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

# その他のPID1問題を解決するinitプロセス
* 軽量init・・・docker-compose.ymlファイル内で`init: true`にするとPID1に軽量initプロセスが使用される
* /sbin/init・・・少し古いコンテナOS(CentOS6系など)ではinitを使う場合に/sbin/initを指定していた。新しいコンテナOSでは/sbin/initはsystemdへのシンボリックリンクとなっている。