# Frontend Lab

HTML/CSS/JavaScriptの基礎を学び、AWS EC2上のFlask APIと連携した記録。

## やったこと

### HTML/CSS基礎
- 見出し・段落・ボタンなどの基本タグ
- styleタグでの色・配置・余白の指定

### JavaScript基礎
- onclickでボタンのクリックイベントを処理
- document.getElementByIdで要素を取得し、textContentを書き換える

### fetch + CORS
- fetchを使ってAPI(api-labのFlask)からJSONデータを取得
- ローカルファイル(file://)からEC2上のAPI(https://)へのアクセスで
  CORSエラーが発生
- Flask側にflask-corsを導入し、CORS(app)で解決

## 学んだこと
- フロントエンド(ローカルのHTML)とバックエンド(クラウド上のAPI)は
  別の場所にあっても、HTTPで繋がっていれば1つのアプリとして動く