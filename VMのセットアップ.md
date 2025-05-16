# VMにFedoraを導入
1. Fedora公式IOSイメージをサイトからダウンロード
2. VMでメモリ半分、CPU半分、40GB程度でFedoraOSで立ち上げ
3. GUIでFedoraをインストール
4. rebootし、ブートローダを選択して立ち上げ
5. クリップボードの設定
```
VirtualBox -> General -> Advanced -> Shared Clipboard -> Bidirectional
```
6. ホスト側に必要なパッケージのインストール
```
sudo dnf install -y fedora-workstation-repositories && \ 
     sudo dnf -y config-manager setopt google-chrome.enabled=1  && \
     sudo dnf install -y google-chrome-stable openssl git make htop ftp
```
7. DockerComposeのインストール&初期設定
```
sudo dnf -y install dnf-plugins-core && \
     sudo and config-manager addrepo —from-repofile=https://download.docker.com/linux/fedora/docker-ce.repo && \
     sudo dnf -y install docker-ce docker-ce-cli containerd.io docker-compose-plugin && \
     sudo usermod -aG docker $USER && \
     sudo systemctl enable docker && \
     reboot
```
8. gitのセットアップ
```
mkdir ~/.ssh/
ssh-keyを ~/.ssh/id_rsaにコピー
chmod 600 ~/.ssh/id_rsa
```

# その他のsetup
* 認証用のファイル作成とローカルへのコピー
* ~/data/の作成
* git cloneし、Dockerのキャッシュの作成
* /etc/hostsファイル内に使用するドメインをセット
* chromeのセキュリティ設定で自動HTTPS補完機能をOFFにする