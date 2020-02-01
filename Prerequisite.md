# 事前準備

- [Heroku](https://github.com/takahitomiyamoto/einstein-platform-services-basic/wiki/Prerequisite-Heroku)
- [Salesforce](https://github.com/takahitomiyamoto/einstein-platform-services-basic/wiki/Prerequisite-Salesforce)

Einstein Platform Services の API をコールするためには、トークンが必要となります。
今回は、Heroku を上手に利用して簡単にトークンを取得するための方法を覚えましょう。

## Herokuk CLI をインストールする

コマンドラインから Heroku に対していろいろな操作をしたいので、まずはじめにインストールします。

> [https://devcenter.heroku.com/articles/heroku-cli#download-and-install](https://devcenter.heroku.com/articles/heroku-cli#download-and-install)

### インストール確認

```sh
heroku update
heroku -v
```

## Heroku アカウントを取得する

メールアドレス 1 個につき Heroku アカウントは 1 個ですので、今回はフリーメールを利用することを推奨します。

> [https://signup.heroku.com](https://signup.heroku.com)

## Heroku アプリケーションを作る

```sh
heroku login
heroku create
```

生成されるアプリケーション名はランダムな文字列で作成されるのでメモしておきましょう。
以降、便宜的に **_einsteindemo_** と呼ぶことにします。

> 【例】 https://**_einsteindemo_**.herokuapp.com/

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

**-----BEGIN RSA PRIVATE KEY-----** から **-----END RSA PRIVATE KEY-----** までが非公開鍵です。
あとで使うのでメモしておいてください。

## トークンを取得する

> https://api.einstein.ai/token

以下の情報を入力して **GET TOKEN** ボタンをクリックしてください。

| 項目                  | 値                  |
| :-------------------- | :------------------ |
| Email or Account ID   | 取得した Account ID |
| Private key           | 取得した非公開鍵    |
| Expiration in minutes | 120                 |

有効期限付きのトークンが生成されました。
あとで使うのでメモしておいてください。

---

:point_left:
[前に戻る](https://github.com/takahitomiyamoto/einstein-platform-services-basic/wiki)
:cloud:
[次に進む](https://github.com/takahitomiyamoto/einstein-platform-services-basic/wiki/Einstein-Language)
:point_right:
