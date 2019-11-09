## 開発環境作成手順

この手順は基本的に　Mac　を対象にします。
Docker を利用する手順であるため、Windows 環境でも動作すると思いますが実機で検証していないため
うまくいかない場合は [Issue](https://github.com/rubyist-connect/rubyist-connect/issues) 等を利用して質問してください。  
また、手順の間違いや他の人も困りそうな補足事項があれば、このWikiを自由に編集してもらって構いません。

### Docker for Mac/Windows のインストール

docker hub にログイン後（要 Sign Up）インストーラーをダウンロードしてください。

予め、Docker Hub で Docker ID（無料）を作成しておく必要があります。

- [Docker Hub](https://hub.docker.com/signup)

インストールに関する詳細については、利用する OS に合った下記の公式ドキュメントをご参照ください。

- [Install Docker for Mac \| Docker Documentation](https://docs.docker.com/docker-for-mac/install/)
- [Install Docker for Windows \| Docker Documentation](https://docs.docker.com/docker-for-windows/install/)

### Gitのインストール

Gitのインストールが済んでいない人はGitをインストールしてください。

- [gitインストールを1分で済ませる【Mac編】](http://www.tettori.net/post/1491/)

### GitHubアカウントの作成

GitHubアカウントを作成していない人はアカウントを作成してください。  
また、必要に応じてSSH認証キーの登録等を済ませておいてください。

- [SSH認証キーをGitHubへ設定する。（Mac用）](http://qiita.com/Mitsunori_Tsukada/items/6886f1f28d9485484822)

### Puma-devのインストール

Puma-devをインストールしておくと、毎回Railsサーバーを立ち上げなくて済むので非常に便利です。（ただしMac限定）  
以下のページを見てインストールしてください。

- [puma & puma\-dev にRails開発環境をより良く。pow代替＆簡単・安全・安定 \- Qiita](https://qiita.com/cyborg__ninja/items/7bfbc9e9f1669e3eed02)

## rubyist-connectの環境構築

これ以降はrubyist-connect固有の環境構築手順になります。

### リポジトリを自分のアカウントにフォークする

https://github.com/rubyist-connect/rubyist-connect/ にアクセスし、画面右上の「Fork」ボタンをクリックして、リポジトリを自分のGitHubアカウントにフォークしてください。

### ローカルマシンにリポジトリをcloneする

フォークしたリポジトリを開いて、SSH URLをコピーします。（画面の右端に表示されています）  
以下のようにして、ローカルにリポジトリをクローンしてください。

````
cd (任意の開発用ディレクトリ)
git clone git@github.com:(あなたのGitHubアカウント)/rubyist-connect.git
cd rubyist-connect
````

### Docker コンテナを起動する

```
docker-compose up -d --build
```

### Docker コンテナ内の PostgreSQL をセットアップする

```
docker-compose run web bin/rails db:setup
```

### settings.local.ymlを用意する

以下のコマンドを使ってsettings.local.ymlをコピーします。

````
cp config/settings.local.yml.sample config/settings.local.yml
````

次に適当なテキストエディタを使って config/settings.local.yml を以下のように編集します。

#### Puma-dev ( https://rubyist-connect.test )を使う場合（推奨）

````yaml
github:
  client_id: '34ce07179a5538130a52'
  secret: '028fafc572b1d3d790acb4d20171d5a3eb200af8'
````

### Puma-devのリンクを作成する

`bin/rails s`ではなく、Puma-devを使って画面を開けるようにしておくと便利です。
Puma-devを使って画面を開く場合は以下の手順でセットアップします。

````
echo 3000 > ~/.puma-dev/rubyist-connect
open https://rubyist-connect.test/
````

ブラウザが起動し、 https://rubyist-connect.test というURLでエラーなく画面が表示されればOKです。

#### 証明書の問題でhttps接続できない場合

puma-dev CAをインストールします。下記のコマンド実行後、システムキーチェーンへの証明書追加が必要です。

```
open ~/Library/Application\ Support/io.puma.dev/cert.pem
```

それでもエラーが出る場合は、以下のissueを参考にしてKeychainの設定を変更し、ブラウザを再起動してください。

https://github.com/puma/puma-dev/issues/84#issuecomment-350131121

### GitHub認証を確認する

GitHub Loginボタンをクリックし、ログインできることを確認してください。

### テストがパスすることを確認する

以下のコマンドを実行し、テストがすべてパスすることを確認してください。

````
docker-compose run web bundle exec rspec
````

## 参考: docker-composeコマンドの使い方

- [初心者向けdocker\-composeコマンド逆引き \- Qiita](https://qiita.com/okyk/items/a374ddb3f853d1688820)
- [docker\-compose コマンドまとめ \- Qiita](https://qiita.com/wasanx25/items/d47caf37b79e855af95f)

## まとめ

以上で環境構築は完了です。

アプリケーションに変更を加える場合は、続けて開発手順を確認してください。

[開発手順](https://github.com/rubyist-connect/rubyist-connect/wiki/How-to-develop)
