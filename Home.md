### 採用担当の方へ。お忙しい中ポートフォリオを閲覧して頂きありがとうございます。

### スケジュール作成webサービス(Ruby on railsにて作成使用)
URL:  https://aqueous-sea-96347.herokuapp.com/

ソースコードリポジトリ:
https://github.com/seri1234/Schedule_

制作過程のブログへのアウトプット:
[はてなブログ](https://k9876.hatenablog.com/archive/category/%E6%88%90%E6%9E%9C%E7%89%A9%E3%81%AE%E5%88%B6%E4%BD%9C%E3%80%802%E4%BD%9C%E5%93%81%E7%9B%AE)


Qiitaへのアウトプット
https://qiita.com/seri1234

### 動作確認環境
PC chromeバージョン: 71.0.3578.80　　スマホ iOS版 chromeバージョン47.02526.107



***

## 作品の説明
### スケジュール作成サービス
node.jsとrailsのブログアプリに引き続き、オリジナルアプリとしては3作品目です。

前回railsチュートリアルベースのアプリを作ったので、今回は0自分で設計し、０からオリジナル作品を作ってみました。  
前回に引き続き、より高度な技術要素を習得できるように、使っている技術レベルを上げて制作してみました。  

このアプリはあなたの一日のスケジュールを保存でき、みんなと共有できるwebサービスです！  

* あなたのツイッターアカウントでログインできます
* 一日のスケジュールを時間別に保存し、閲覧できます
* 作ったスケジュールはカラフルなタイムラインのグラフで確認できます
* グラフのタイムラインにカーソルを置くと(スマホならタップ)詳細な時間が表示されます。
* 他の人のプロフィールからその人のスケジュールを見て参考にできます



### 製作期間
9日ほど。
現在も付け足したい機能を継続制作中

### 今回の制作で得られた知見と工夫、努力した点

このwebアプリの作成を通して得られた知見

* gitのシステムのより深い理解と様々な使い方（ブランチの概念、originの概念、マージの概念、コマンドの使い方:checkout , add ,  commit,  merge ,  barnch , reflog ,reset、各種オプション、やらかした際の復旧方法etc...,）

* チーム開発を意識した、githubのより突っ込んだ使い方の会得(タスクのissue管理 , issueと連帯させたプルリクやcommitの発行(マージされたらIssueもcloseされる)

* 各モデルのリレーションシップや、外部ライブラリ等データの使用目的に合わせた保存するべきデータの内容等から考えた、0からの自作モデル設計

* 各モデルや各コントローラとの関連性も考えたURLやルーティング等の設計（resourceの入れ子構造など）

* Twitter認証用ライブラリominiauthを使った、TwitterOAuth認証の実装方法とテストの方法

* ビューとモデルに合わせたコントローラの条件分岐の実装方法

* バグの原因を潰すための、before_actionを使ったコントローラのアクセス制限

 * コントローラにおけるDBデータオブジェクトの取扱い

 * グラフ描画用ライブラリchartkickの使い方と実装方法。

 * chartkickで扱えるようにDBの複数カラムのデータを加工して配列にして渡す、自作メソッドの実装と文字列操作の方法。

 * セレクトメニューの使い方と実装方法

 * seedsファイルの設定方法

 * 条件分岐や、ログインユーザーとアクションの関係性を考えた単体テストと統合テスト

 *  httpメソッド(post get,delete等)のオーソドックスな使い方のや、セッションの扱い方の復習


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