# VMにFedoraを導入
1. Fedora公式IOSイメージをサイトからダウンロード
2. VMでメモリ半分、CPU半分、40GB程度でFedoraOSで立ち上げ
3. GUIでFedoraをインストール
4. rebootし、ブートローダを選択して立ち上げ
5. クリップボードの設定
```
VirtualBox -> General -> Advanced -> Shared Clipboard -> Bidirectional
```
6. GoogleChromeをインストール&opensslのインストール
```
sudo dnf update && \
     sudo dnf install -y fedora-workstation-repositories && \ 
     sudo dnf config-manager --set-enabled google-chrome && \
     sudo dnf install -y google-chrome-stable openssl
```
7. ホストOSにあるSSH設定ファイルをコピー(リポジトリをgit cloneできれば何でも良い)
8. DockerComposeのインストール&初期設定
```
sudo dnf remove docker-selinux && \
     sudo dnf -y install dnf-plugins-core && \
     sudo dnf config-manager --add-repo https://download.docker.com/linux/fedora/docker-ce.repo && \
     sudo dnf -y install docker-ce docker-ce-cli containerd.io docker-compose-plugin && \
     sudo groupadd docker && \
     sudo usermod -aG docker $USER && \
     sudo newgrp docker && \
     sudo systemctl enable docker && \
     sudo systemctl start docker
```