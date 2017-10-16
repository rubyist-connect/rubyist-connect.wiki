## デプロイ手順

このドキュメントではrubyist-connectをHerokuにデプロイする手順を説明します。

うまくいかない場合は [Issue](https://github.com/yuji-shimoda/rubyist-connect/issues) 等を利用して質問してください。  
また、手順の間違いや他の人も困りそうな補足事項があれば、このWikiを自由に編集してもらって構いません。

## 最初のセットアップ

すでに完了している人は読み飛ばしてもらって構いません。

### Heroku Toolbeltのインストール

Heroku Toolbeltをインストールします。

https://toolbelt.heroku.com/

### Git remoteの登録

以下のコマンドでGit remoteを登録します。

````
$ heroku git:remote --remote heroku-staging -a rubyist-connect-staging
$ heroku git:remote --remote heroku-production -a rubyist-connect

# 確認（heroku-productionとheroku-stagingが追加されていればOK）
$ git remote   
heroku-production
heroku-staging      
origin
upstream
````

### Collaborator権限の取得

Herokuにデプロイするためには、HerokuのCollaborator権限が必要です。  
権限がない場合は、システム管理者(yuji-shimoda)に権限の付与を依頼してください。

## rubyist-connectのデプロイ手順

セットアップが完了したら以下の手順でデプロイします。

### 最新コードのコードを取得する

GitHubから最新のコードを取得します。

````
git checkout master
git pull

# もしくは
git checkout master
git fetch upstream
git merge upstream/master
````

### テストを実行する

テストを実行し、すべてパスすることを確認します。

````
bin/rspec
````

### デプロイを実行する

デプロイを実行します。

````
# stagingにデプロイする場合
git push heroku-staging master

# stagingにmaster以外のブランチをデプロイする場合
git push heroku-staging some-feature:master

# productionにデプロイする場合
git push heroku-production master
````

#### db:migrateについて

デプロイと同時にマイグレーションは実行されるようになっています。

参考：[Herokuでデプロイと同時にrake db:migrateを実行する \- Qiita](https://qiita.com/m_nakamura145/items/2eafb2dc9f8a459670b6)

#### 【重要】デプロイ時の注意点

- productionにデプロイする場合は必ずstagingでの動作環境を行ってからデプロイすること。
- 既存データの更新が必要な場合など、単純なプログラム更新だけで終わらない場合は適切なデプロイ手順を考えること。
  - 失敗すると致命的な問題が発生する場合は事前に手順書を作成し、その手順に従ってデプロイを行う。
  - デプロイ中にユーザーに操作されるとデータの不整合が発生そうな場合は、サービスを一時的にサービスを停止させる。
  - 必要に応じてデプロイ直前にデータベースのバックアップも行う。
  - 手順書にはロールバック手順も書く。
  - できればペアでデプロイを行う。

### 動作確認する

デプロイが完了したら動作確認してください。

https://rubyist-connect-staging.herokuapp.com/

https://rubyist.co/nnect

## Heroku Tips集

`rubyist-connect-staging`になっている部分は必要に応じて`rubyist-connect`に置き換えてください。

### Rails consoleを開く

データの更新を行わない場合

````
heroku run rails c --sandbox -a rubyist-connect-staging
````

データの更新を行う場合

````
heroku run rails c -a rubyist-connect-staging
````

Secret baseやAPI token等、クレデンシャルな情報はheroku.ymlに保存せず、個別に登録してください。

````
heroku config:set SECRET_KEY_BASE=xxxx -a rubyist-connect-staging
````

### Heroku上の環境変数を確認する

````
heroku config -a rubyist-connect-staging
````

### rakeコマンドを実行する

````
heroku run rake (コマンド名) -a rubyist-connect-staging

# 例
heroku run rake routes -a rubyist-connect-staging
````

### インスタンスを再起動する

````
heroku restart -a rubyist-connect-staging
````

### 一時的にシステムを停止する

データのメンテナンス等が必要な場合は以下のコマンドでシステムを停止することができます。

````
heroku maintenance:on -a rubyist-connect-staging
````

再開させる場合は off してください。

````
heroku maintenance:off -a rubyist-connect-staging
````

### データベースのバックアップを手動実行する

PG Backups add-onを使うと定期的にバックアップを実行してくれますが、手動実行したい場合は以下のコマンドを実行します。

````
heroku pg:backups:capture -a rubyist-connect-staging
````

現在保存されているバックアップの一覧は以下のコマンドで確認できます。

````
heroku pg:backups -a rubyist-connect-staging
````
