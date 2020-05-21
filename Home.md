### 採用担当の方へ。お忙しい中ポートフォリオを閲覧して頂きありがとうございます。

### スケジュール作成共有webサービス(Ruby on railsで作成)
URL:  https://aqueous-sea-96347.herokuapp.com/
無料枠のHerokuで作っていますので、アクセス時サーバーの立ち上がりに多少時間が掛かることがあります。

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
### スケジュール作成共有サービス
node.jsとrailsのブログアプリに引き続き、オリジナルアプリとしては3作品目です。

前回railsチュートリアルベースのアプリを作ったので、今回は0から自分で設計したオリジナル作品を作ってみました。  
前回に引き続き、より高度な技術要素を習得できるように、使っている技術レベルを上げて制作してみました。  

このアプリはあなたの一日のスケジュールを保存でき、みんなと共有できるwebサービスです！  

* あなたのツイッターアカウントでソーシャルログインできます
* 一日のスケジュールを時間別に保存し、閲覧できます
* 作ったスケジュールはカラフルなタイムラインのグラフで確認できます
* グラフのタイムラインにカーソルを置くと(スマホならタップ)詳細な時間が表示されます。
* 自分のスケジュールは他者に共有され、また他者のプロフィールからその人のスケジュールを見て参考にできます



### 製作期間
9日ほど。

### 今回の制作で得られた知見と工夫、努力した点

このwebアプリの作成を通して得られた知見

* gitのシステムのより深い理解と様々な使い方（ブランチの概念、originの概念、マージの概念、コマンドの使い方:checkout , add ,  commit,  merge ,  barnch , reflog ,reset、各種オプション、やらかした際の復旧方法etc...,）

* チーム開発を意識した、githubのより突っ込んだ使い方の会得(タスクのissue管理 , issueと連帯させたプルリクやcommitの発行、開発ブランチをgithub上でマージして、issueをcloseさせる)

* 各モデルのリレーションシップや、外部ライブラリ等データの使用目的に合わせ、保存するべきデータの内容等から考えた、0からの自作モデル設計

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

作成前に作った要件定義です。

#### 以下の機能要件を実装したい

* ユーザー登録機能(TwitterOAuth認証)
* ログイン、ログアウト機能
* ログインユーザー一覧表示機能（ページネーション）
* ユーザ情報表示機能
* ログインしたユーザーは自分の一日のスケジュールを立てることができる。
* タイムスケジュールも作ることができる
* スケジュールはグラフとして表示できる
*　スケジュールは登録ユーザーと共有され、他者のスケジュールも見ることができる。

### twitter認証機能のライブラリの選定

広く使われていて、情報も多い外部ライブラリのomniauthを使用

https://github.com/arunagw/omniauth-twitter

### スケジュールのグラフ表示ライブラリの選定

タイムライン表示機能があり、現在進行系でアップデートもされているChartkickを使用

https://chartkick.com

### DBモデル設計

Userモデル（登録ユーザ情報）
omniauthに合わせて設計

|主キー|名前|プロバイダー名|UID|ユーザー画像url|
|:---|:---|:---|:---|:---|
|id|user_name|:provider|uid|image_url|
|integer型|string型|string型|string型|string型|

DayScheduleモデル

|外部キー|主キー|一日の予定|
|:---|:---|:---|
|User_id|day_schedule_id|day_schedule|
|integer型|integer型|string型|

<br>
TimeScheduleモデル

|外部キー|主キー|一つの予定単位|始まりの時間|終わりの時間|
|:---|:---|:---|:---|:---|
|DaySchedule_id|time_schedule_id|time_schedule|start_time|end_time|
|integer型|integer型|string型|string型|string型|

### URL設計一覧


|パス| HTTPメソッド | URL |コントローラ#アクション| 説明 |
|:---|:---|:---|:---|:---|
|root_path|GET| /|home#index|Homeページ|
| |GET|/auth/:provider/callback|sessions#create|ログイン|
| logout_path| DELETE| /logout|sessions#destroy|ログアウト|
| users_path| GET|/users|users#index|ユーザー一覧ページ|
|user_path| GET|/users/:id|users#show|ユーザー情報ページ|
|同上|DELETE|/users/:id|users#destroy|idのユーザーを削除|
|schedule_time_schedules_path|POST|/schedule/:schedule_id/time_schedules|time_schedules#create|タイムスケジュールを作成|
|new_schedule_time_schedule_path| GET|    /schedule/:schedule_id/time_schedules/new|time_schedules#new|タイムスケジュール作成ページ|
|schedule_time_schedule_path| DELETE| /schedule/:schedule_id/time_schedules/:id|time_schedules#destroy|タイムスケジュール削除|
|schedule_index_path| POST  | /schedule|schedule#create|一日のスケジュールを作成|
|new_schedule_path| GET    |/schedule/new|schedule#new|一日のスケジュール作成ページ|
| schedule| GET  |  /schedule/:id|schedule#show|スケジュール確認ページ|
|同上     | DELETE| /schedule/:id|schedule#destroy|スケジュールの削除|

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