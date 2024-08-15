# VMにFedoraを導入
1. Fedora公式IOSイメージをサイトからダウンロード
2. VMで40GB程度でFedoraOSで立ち上げ
3. GUIでFedoraをインストール
4. rebootし、ブートローダを選択して立ち上げ
5. GoogleChromeをインストール
```
sudo dnf install -y fedora-workstation-repositories && \ 
    sudo dnf config-manager --set-enabled google-chrome && \
    sudo dnf install -y google-chrome-stable
```
6. ホストOSにあるSSH設定ファイルをコピー
7. opensslのインストール
```
sudo dnf install -y openssl
```