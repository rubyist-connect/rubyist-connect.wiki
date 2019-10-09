## 開発環境作成手順

この手順は基本的にMacを対象にします。

うまくいかない場合は [Issue](https://github.com/rubyist-connect/rubyist-connect/issues) 等を利用して質問してください。  
また、手順の間違いや他の人も困りそうな補足事項があれば、このWikiを自由に編集してもらって構いません。

## 基本的な環境構築

すでに完了している人は読み飛ばしてもらっても構いません。

### rbenvのインストール

Rubyのバージョン管理はrbenvで行うことを推奨します。  
以下はrbenvのセットアップを説明しているサイトの例です。

[OS X で rbenv を使って ruby 1.9.3 or 2.0.0 の環境を作る](http://qiita.com/sora_h/items/9dd797f42e7bea674705)

ただし、2013年の記事なので情報が古くなっている部分があるかもしれません。  
適宜、ネットの情報を参考にしながらrbenvをインストールしてください。

また、rbenv-gem-rehashを入れておくと面倒な`rbenv rehash`の実行が不要になるので、あわせてインストールしておくことをオススメします。

[rbenv を使っているなら rbenv-gem-rehash を使おう](http://qiita.com/riocampos/items/f0fe7217972b312c4f3a)

### 適切なバージョンのRubyのインストール

rbenvを使ってRubyをインストールしてください。  
rubyist-connectで使用しているRubyのバージョンは以下のファイルで確認できるので、同じバージョンのRubyをインストールします。

https://github.com/rubyist-connect/rubyist-connect/blob/master/.ruby-version


#### rubyist-connectで利用しているRubyのバージョンが見つからない場合

既に rbenv を利用しているが、rbenv install -l で 対象のバージョンがリストに無い場合は以下を実行してください。  
（Ruby 2.2.0を例として挙げます）

```
$ brew update && brew upgrade ruby-build
$ rbenv install 2.2.0
```

それでもRuby 2.2.0がリストにない場合は下記サイトを参考にruby-buildを最新にして下さい。

[rbenv install -l で最新バージョンが出ない時の対処](http://qiita.com/yahsan2/items/afbabacfd414d13a1504)

### Chrome のインストール

JavaScriptを使うUIのテストにはChrome（Chrome Headless）を使うので、Chromeをインストールしてください。

### PostgreSQLのインストール

PostgreSQLをインストールしてください。  
Homebrewでインストールするのが手軽だと思います。

[Homebrewを使ったPostgreSQLのインストール(Mac OS Lion)](http://qiita.com/tstomoki/items/0f1a930bd42a8e1fdaac)

Homebrewをインストールしていない場合は、先にHomebrewをインストールしてください。

[MacにHomebrewをインストールする](http://d.hatena.ne.jp/yk5656/20141118/1417944215)

このあたりの情報も変化が激しいので、適宜ネット上の最新情報を参考にしてみてください。

#### initdb: cannot be run as root というようなエラーが出る場合

途中で次のようなエラーが出た場合、Homebrewの権限がまずいかもしれません。

```
initdb: cannot be run as root
Please log in (using, e.g., "su") as the (unprivileged) user that will
own the server process.
Warning: The post-install step did not complete successfully
You can try again using `brew postinstall postgresql`
```

`brew install xxx`で`Error: Permission denied`が出たため`sudo brew xxx`を実行していましたが、root権限で実行しちゃだめとのエラーなので、brewディレクトリの権限を変更する必要があります。  
（your_nameの部分は自分のユーザーに置き換えてください）

```
sudo chown -R $USER /usr/local
sudo chown -R $USER /Library/Caches/Homebrew
sudo chown -R $USER /Users/your_name/Library/Logs/Homebrew
```

### Gitのインストール

Gitのインストールが済んでいない人はGitをインストールしてください。

[gitインストールを1分で済ませる【Mac編】](http://www.tettori.net/post/1491/)

### GitHubアカウントの作成

GitHubアカウントを作成していない人はアカウントを作成してください。  
また、必要に応じてSSH認証キーの登録等を済ませておいてください。

[SSH認証キーをGitHubへ設定する。（Mac用）](http://qiita.com/Mitsunori_Tsukada/items/6886f1f28d9485484822)

### Puma-devのインストール

Puma-devをインストールしておくと、毎回Railsサーバーを立ち上げなくて済むので非常に便利です。（ただしMac限定）  
以下のページを見てインストールしてください。

[puma & puma\-dev にRails開発環境をより良く。pow代替＆簡単・安全・安定 \- Qiita](https://qiita.com/cyborg__ninja/items/7bfbc9e9f1669e3eed02)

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

### 必要なGemをインストールする

Bundlerを使って、Gemをインストールしてください。

````
bundle install -j4
````

bundleコマンドが見つからない場合は、先にgemをインストールしてください。

````
gem install bundler
````

### 開発用/テスト用データベースを作成する

rakeコマンドを使って開発用/テスト用データベースを作成してください。

````
bin/rake db:create:all
bin/rake db:migrate
````

### 動作確認用のサンプルデータを作成する

rakeコマンドを使って動作確認用のサンプルデータを作成してください。  
**※ローカル環境に既存データがある場合はすべて削除されます。注意してください。**

```
bin/rake db:seed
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

#### rails s ( http://localhost:3000 )を使う場合

````yaml
github:
  client_id: 'f11237c6b02251033dea'
  secret: '48f3a84d6c5a89c4a017a550ac8aa880618bb26d'
````

### Puma-devのリンクを作成する

`bin/rails s`ではなく、Puma-devを使って画面を開けるようにしておくと便利です。
Puma-devを使って画面を開く場合は以下の手順でセットアップします。

````
puma-dev link -n rubyist-connect
````

ブラウザが起動し、 https://rubyist-connect.test というURLでエラーなく画面が表示されればOKです。

#### 証明書の問題でhttps接続できない場合

puma-dev CAをインストールします。puma-dev CAは下記のパスにあります。

```
~/Library/Application\ Support/io.puma.dev/cert.pem
```

それでもエラーが出る場合は、以下のissueを参考にしてKeychainの設定を変更し、ブラウザを再起動してください。

https://github.com/puma/puma-dev/issues/84#issuecomment-350131121

#### Puma-devのTips

````
# サーバーの再起動
touch ./tmp/restart
````

新しいGemをインストールしたり、config以下のファイルを変更したりした場合は、サーバーを再起動しないと変更が反映されない場合があります。

### GitHub認証を確認する

GitHub Loginボタンをクリックし、ログインできることを確認してください。

### テストがパスすることを確認する

以下のコマンドを実行し、テストがすべてパスすることを確認してください。

````
bin/rspec
````

## まとめ

以上で環境構築は完了です。

アプリケーションに変更を加える場合は、続けて開発手順を確認してください。

[開発手順](https://github.com/rubyist-connect/rubyist-connect/wiki/How-to-develop)