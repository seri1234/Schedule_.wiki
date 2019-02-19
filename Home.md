### 採用担当の方へ。お忙しい中ポートフォリオを閲覧して頂きありがとうございます。

***

### スケジュール作成webサービス(Ruby on railsを使用)
URL:  https://floating-oasis-67364.herokuapp.com/

・以下は本サービスの使い方です
  
>[本作品の使い方と要点をまとめたスライドへのリンクです](https://docs.google.com/presentation/d/e/2PACX->1vRx8VMqn4zAxhX5QB_OKomRhFgxGSIj6bg1hECEIGLMyfFLZ_uyw7k7jyrk9rvwtGA8Uw0JUvvjQCmv/pub?start=false&loop=false&delayms=3000)


> 


ソースコードリポジトリ

https://github.com/seri1234/rails_blog


### 動作確認環境
PC chromeバージョン: 71.0.3578.80　　スマホ iOS版 chromeバージョン47.02526.107

> 注...記事に対するコメントにAjaxを使っていますが、JavaScriptが使えない設定のブラウザでも動作するように設計してあります。


***

## 作品の説明
### 記事投稿サービス
割とガッツリRuby on Railsを独学したので、それを使用して作品を作ってみました。

Railsチュートリアルで作るツイッタークローンをベースとして、色々機能を追加し、自分が作りたいサービスを作りました。

node.js/expressで前に作った記事投稿サービスに続き、ブログ形式で記事投稿できるwebサービスです。

サーバサイド側の使用言語/FWはRuby on Railsです。

同じものを作っても意味がないので、今回はより高度な技術要素を習得できるように、使っている技術レベルを上げて制作してみました。



### 製作期間
メイン部分は８日ほど。
現在も付け足したい機能を継続制作中

### 今回の工夫と努力した点
前回が割とシンプルな記事投稿だったので、今回はより高度な機能を学習して、使ってみました。

今回新しく追加した機能

* 多人数ユーザー登録機能

* ユーザーログイン機能

* 永続的ログイン機能(HTTP cookieを使ったremember me機能)

* 登録ユーザー一覧表示機能

* 登録ユーザープロフィール画面

* 管理ユーザーのみ、記事を削除できる機能

* 記事一覧表示機能（ユーザーと記事との間にリレーションシップを持たせたモデリング）

* 記事省略表示機能（本文を50文字のみ表示、記事の続きを読む、或いはタイトルから記事詳細表示ページへ）

* UTC（協定世界時）ではなく、日本標準時間を表示できるようにメソッドを組む

* 記事一覧とユーザー一覧のページネーション機能

* 記事詳細表示機能

* 画像アップロード機能(amazonS3使用)

* 記事に対してコメントできる機能(Ajaxと、Javascriptが使えない場合に備えて普通のウェブAPI両方で実装。ユーザーモデルと記事モデルとコメントモデルの関係性を記述した、より複雑なDBモデリング)

***

### 要件定義

以下の機能要件を実装したい


* 登録ユーザー登録機能
* 登録ユーザーログイン機能
* 登録ユーザーのみ記事投稿ページで記事を投稿できる
* 登録ユーザーのみ、記事を削除できる。
* 管理者ユーザーのみ登録ユーザーを削除できる
* 登録ユーザーは記事に対してコメントできる
* 登録ユーザー一覧表示ページ
* 登録ユーザー情報ページ
* 記事一覧表示ページ（タイトル、省略された本文、投稿者、投稿日時、が表示される）
* 記事一覧と、登録ユーザー一覧にはページネーション機能を付ける
* 記事詳細表示(タイトル、省略された本文、投稿者、投稿日時、記事に対するコメントが表示され、登録ユーザーのみコメントを投稿できる)
* 記事と、ユーザー作成時画像もアップロードできる
* 記事とコメントは誰でも見れる（Home画面にて新しい順に一覧表示）
* 記事詳細表示機能


### URL設計一覧


|パス| HTTPメソッド | URL  | 説明 |
|:---|:---|:---|:---|
|root_path| GET   | /|Homeページ|
|about_path| GET   | /about|アバウトページ |
|contact_path| GET   | /contact|連絡先ページ|
|signup_path| GET   | /signup|新規ユーザ登録ページ|
|同上| POST  | /signup|新規ユーザーをDBに保存|
|login_path| GET   | /login|ログインページ|
|同上| POST  | /login|ログイン|
|logout_path| DELETE| /logout|ログアウト|
|users_path| GET   | /users|ユーザー一覧ページ|
|edit_user_path| GET   | /users/:id/edit|ユーザー情報更新ページを表示|
| user_path| GET   | /users/:id|ユーザープロフィールページを表示|
|同上| PATCH | /users/:id|ユーザー情報を更新してDBに保存|
|同上| DELETE| /users/:id|ユーザー情報を削除|
|post_comments_path| POST  | /posts/:post_id/comments|コメントを保存 |
|posts_path| POST  | /posts|記事を投稿してDBに保存|
|post_path| GET   | /posts/:id|記事詳細ページを表示|
|同上|DELETE | /posts/:id|記事を削除|

***


### 使用した言語、技術要素
* 開発,仮想環境   cloud9,
* 言語,FW	    Ruby/Ruby on Rails,JQuery,HTML/CSS(Bootstrap)
* DB		    PostgreSQL,O/RマッパーActiveRecord
* ホスティングサービス  　Heroku
* コード/バージョン管理サービス   Git/GitHub
* 単体/統合テスト　　　　minitest


### 今回の学習の参考にした書籍、webサイト、オンラインプログラミング学習サービス
webサイト
 * Qiita    https://qiita.com/
 * Stack Overflow  https://ja.stackoverflow.com/
 * Railsチュートリアル　　https://railstutorial.jp/
 * Ruby on Rails ガイド　　https://railsguides.jp/

***