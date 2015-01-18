## 開発手順

このドキュメントではrubyist-connectの開発手順を説明します。

うまくいかない場合は [Issue](https://github.com/rubyist-connect/rubyist-connect/issues) 等を利用して質問してください。  
また、手順の間違いや他の人も困りそうな補足事項があれば、このWikiを自由に編集してもらって構いません。

### 本家リポジトリをリモートリポジトリとして登録する

本家リポジトリをupstreamという名前のリモートリポジトリとして登録します。  
なお、この作業を実施するのは最初の一回だけです。

````
git remote add upstream git@github.com:rubyist-connect/rubyist-connect.git
````

### 本家リポジトリの最新状態を取り込む

以下の手順で本家リポジトリの最新状態を取り込みます。

````
git checkout master
git fetch upstream
git merge upstream/master
````

### テストが全てパスすることを確認する

テストが全てパスすることを確認してください。

````
bin/rspec
````

#### テストが動かない/失敗する場合の原因と対策

- migrationが追加された => `bin/rake db:migrate` を実行
- Gemfileが更新された => `bundle install -j4` を実行
- Rubyのバージョンが上がった => `.ruby-version` を確認して、そのバージョンのRubyをインストール、その後 `bundle install -j4`
- [Travis CI](https://travis-ci.org/rubyist-connect/rubyist-connect)がFailしている => できれば原因を調整して修正する（GitHub issueの発行＆pull request作成）。難しそうならGitHub issueに報告する。
- その他 => コミットログ等を確認して、自力で解決する。難しそうならGitHub issueに報告する。必要に応じてWikiやREADMEを更新する。

### Gitterに参加する

[README](https://github.com/rubyist-connect/rubyist-connect)に表示されているGITTERバッジをクリックし、Gitter（チャット）にジョインしてください。

### 対応するissueを他のメンバーに宣言する

Issueは以下のページにあります。

https://github.com/rubyist-connect/rubyist-connect/issues

未着手のissueであれば誰でも対応可能です。どんどんissueを消していってください！

#### コミッタの場合

GitHub issueから対応するissueを選択し、自分をAssigneeにしてください。  
これで「このissueは私がやります」のサインになります。

#### コントリビュータの場合

Gitterで「～のissueをやります！」と宣言してください。

#### issueの内容で不明な点がある場合

issueのコメント欄を使って議論してください。

### 開発用ブランチを作成する

本家リポジトリの最新状態を取り込んだら、開発用ブランチを作成します。

````
git checkout -b (任意のブランチ名)
````

### 開発を実施する

開発用ブランチ内で開発を実施します。

仕様が変わった場合は原則としてテストコードの追加や変更も実施してください。

#### 環境変数の追加や変更について

環境変数は極力使わず、rails_configを利用してください。

https://github.com/railsconfig/rails_config

どうしても環境変数を使わなければいけない場合は、`config/heroku.yml`で環境変数を編集します。  
クレデンシャルな情報であれば、`config/heroku.yml`には記述せず、直接Herokuに環境変数を設定します。  
詳しい内容はコミッタチームに確認してください。

### テストを実行する

開発が終わったらテストを実行し、すべてパスすることを確認してください。

````
bin/rspec
````

### GitHubにpushする

テストがすべてパスすることを確認したら、GitHubにpushしてください。

````
git push -u origin (開発用ブランチ名)
````

### Pull requestを作成する

GitHubで自分のアカウントにフォークしたrubyist-connectを開き、pull requestを作成します。  

pull requestの作成手順は以下のページの「3. GitHub上で、Pull Requestを作成する」以降を参考にしてみてください。

[GitHub初心者はForkしない方のPull Requestから入門しよう](http://blog.qnyp.com/2013/05/28/pull-request-for-github-beginners/)

なお、pull requestの送信先は「rubyist-connect:master（本家リポジトリ）」になります。

#### Pull request時の注意点

- Pull requestのコメントには対応したissueのURLを含めてください。
- デザイン関連の変更はコードだけでは確認しづらいので、コメント欄に画面キャプチャを付けてください。=> [参考](https://github.com/rubyist-connect/rubyist-connect/pull/189)
- デザイン関連以外でも画面の変更が伴うPull requestはできるだけキャプチャを付けてください。

開発手順は以上です。

**参考文献**

- [GitHubでFork/cloneしたリポジトリを本家リポジトリに追従する](http://qiita.com/xtetsuji/items/555a1ef19ed21ee42873)