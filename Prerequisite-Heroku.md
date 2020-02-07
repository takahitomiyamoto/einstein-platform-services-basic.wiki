# Heroku

Einstein Platform Services の API をコールするためには、トークンが必要となります。
今回は、Heroku を上手に利用して簡単にトークンを取得するための方法を覚えましょう。

## Herokuk CLI をインストールする

コマンドラインから Heroku に対していろいろな操作をしたいので、まずはじめにインストールします。

> [https://devcenter.heroku.com/articles/heroku-cli#download-and-install](https://devcenter.heroku.com/articles/heroku-cli#download-and-install)

### インストール確認

#### バージョンを最新化

```sh
heroku update
```

#### バージョンを確認

```sh
heroku -v
```

## Heroku アカウントを取得する

メールアドレス 1 個につき Heroku アカウントは 1 個ですので、今回はフリーメールを利用することを推奨します。

> [https://signup.heroku.com](https://signup.heroku.com)

### ヒント

たとえば Gmail アドレスであれば、エイリアスを利用すると便利です。

> 【例】 taro.yamada`+heroku0207`@gmail.com

## クレジットカード情報を登録する

Heroku アプリケーションに Einstein アドオンを追加するためには、クレジットカード情報の登録が必要です。
今回は無料の範囲内で利用するため、課金はされません。
心配なかたは後日、クレジットカード情報を削除するようにしてください。

こちらの URL にアクセスすると、クレジットカード登録画面が開きます。

> https://heroku.com/verify

### ヒント

どうしてもクレジットカード情報を入力したくない、あるいはいますぐにわからないというかたは、
Heroku アカウント取得時に利用したフリーメールアドレスで、Salesforce の Developer edition 環境をこのタイミングで取得してください。

> https://developer.salesforce.com/signup

その後、以下の手順で Einstein Platform のサインアップを完了させてしてください。

> https://trailhead.salesforce.com/ja/content/learn/projects/build-a-cat-rescue-app-that-recognizes-cat-breeds/cat-recognition-app-einstein-platform-account

## Heroku アプリケーションを作る

### Heroku へログイン （パスワードを求められたら間違えずゆっくり入力）

```sh
heroku login
```

### Heroku アプリケーションを作成

```sh
heroku create
```

生成されるアプリケーション名はランダムな文字列で作成されるのでメモしておきましょう。
以降、便宜的に _`einsteindemo`_ と呼ぶことにします。

> 【例】 https://_`einsteindemo`_.herokuapp.com/

### ヒント

Windows + Google Chrome の組み合わせだと `heroku login` のコマンドがうまく動作しない場合があります。
その場合は、`heroku login -i` を利用します。

## Einstein アドオンを追加する

```sh
heroku addons:create einstein-vision:starter -a einsteindemo
```

## Account ID を取得する

```sh
heroku config:get EINSTEIN_VISION_ACCOUNT_ID -a einsteindemo
```

メールアドレス形式のものが Account ID です。
あとで使うのでメモしておいてください。

## 非公開鍵を取得する

```sh
heroku config:get EINSTEIN_VISION_PRIVATE_KEY -a einsteindemo
```

`-----BEGIN RSA PRIVATE KEY-----` から `-----END RSA PRIVATE KEY-----` まで丸ごと非公開鍵です。
「einstein_platform.pem」という名前でテキストファイルに保存してください。

## トークンを取得する

> https://api.einstein.ai/token

以下の情報を入力して `GET TOKEN` ボタンをクリックしてください。

| 項目                  | 値                                                                          |
| :-------------------- | :-------------------------------------------------------------------------- |
| Email or Account ID   | 取得した Account ID                                                         |
| Private key           | 取得した非公開鍵 (einstein_platform.pem) ※[ファイルを選択] からアップロード |
| Expiration in minutes | 120                                                                         |

有効期限付きのトークンが生成されました。
あとで使うのでメモしておいてください。

---

:point_left:
[前に戻る](https://github.com/takahitomiyamoto/einstein-platform-services-basic/wiki/Prerequisite)
:cloud:
[次に進む](https://github.com/takahitomiyamoto/einstein-platform-services-basic/wiki/Prerequisite-Salesforce)
:point_right:
