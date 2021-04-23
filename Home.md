# ポートフォリオ

Tell Me　保育園の連絡帳アプリ
======================

### 概要

練習で作ったアプリをベースに認証機能、管理者画面を導入。連絡帳の更新だけではなく子供の様子やその日の連絡を流せるタイムラインを新たに実装。

* * *

  

### 使用技術

*   フロント
    *   React
    *   TypeScript
*   認証
    *   firebase or cognito(with devise)
*   バックエンド
    *   Ruby on Rails
*   データベース
    *   MySQL
*   インフラ
    *   ECS Fargate
    *   Docker
*   Webサーバー
    *   Nginx
*   テスト
    *   RSpec
    *   Jest

### 画面設計

*   Homeページ
    *   「保育園の先生はこちら」と「保護者様はこちら」というボタンを設置して、個別のログインページに誘導
    *   アプリの説明みたいなのを書いてもいい
*   Loginページ
    *   管理者ログインと保護者ログインで表示を少しかえる。
    *   id or email and passwordで認証
    *   Homeにある「保育園の先生はこちら」を押すとparamsで0を「保護者様はこちら」を押すとparamsで1を送って、paramsの値で条件分岐させて表示を分ける（?）
*   ログイン後Topページ
    *   子供のプロフィール（写真、年齢、名前、好きな食べ物、好きな遊び）
    *   連絡帳登録画面、タイムラインに遷移できる（Headerから？それとも何かメニューを作る？）
*   Notebook登録ページ
    *   練習のアプリと少し違って、登録フォームとDatePickerを同じページに配置。Datepickerで日付を選択したら、DatePickerの下に登録フォームが出てくるイメージ
*   Timelineページ
    *   管理者が連絡をタイムラインに投稿できる。保護者はタイムラインに投稿はできないが、投稿にいいね、コメントできる
*   User登録ページ
    *   ユーザー・教員登録画面（許可された人しか登録できな仕組みを考える必要あり）

  

### テーブル設計

1.  Notebook
    *   kid\_id(integer/foreign key), body\_temperature(integer), bath(boolean), mood(integer(enum)), breakfast(text),dinner(text), memo(text)
2.  Kid
    *   daycare\_id(integer/foreign key), name(string), email(string), password(string),age(integer), favorite\_food(string), favorite\_play(string)
3.  Teacher
    *   daycare\_id(integer), name(string)
4.  Post
    *   teacher\_id(integer)
5.  Comment
    *   teacher\_id(integer),kid\_id(integer): どちらか一方はnullでもOK（テーブルを分けるべき？）
    *   post\_id(integer)
6.  Like
    *   kid\_id(integer), post\_id(integer)
7.  Daycare(Daycareごとにタイムラインの表示を変えないといけないので必要)
    *   name(string)

###   

### API設計

get daycares/:id/kids/:id ある保育園のある子供取得

post daycares/:id/kids ある保育園の子供登録

put daycares/:id/kids/:id 　子供の情報更新

delete daycares/:id/kids/:id or 論理削除

  

get daycares/:id/notebooks/:id 特定の保育園のある子供の連絡ノート取得



### コンポーネント

*   atoms
    *   Button
    *   Alert
    *   DatePicker
    *   Spinner
    *   TextArea
    *   TextField
*   molecules
    *   DraggableDialog(仮)
    *   RadioButtonGroup
    *   SimpleMenu
*   organisms
    *   Header
    *   Footer
    *   InputOfNotebook
    *   LoginPaper
    *   PostPaper or PostCard(molecules?)
    *   CommentPaper(molecules?)
*   templates
    *   DefaultTemplate.tsx headerとfooter両方ある
    *   GuestTemplate.tsx footerだけのテンプレート(LoginとHome)
*   pages
    *   Home
    *   Top
    *   Notebook
    *   Login
    *   Timeline
    *   Registration

  

###