# 事前準備

## Heroku アカウントを取得する

- [https://signup.heroku.com](https://signup.heroku.com)

## Herokuk CLI をインストールする

- [https://devcenter.heroku.com/articles/heroku-cli#download-and-install](https://devcenter.heroku.com/articles/heroku-cli#download-and-install)

### インストール確認

```sh
heroku update
heroku -v
```

## Heroku にログインする

```sh
heroku login
```

## Heroku アプリケーションを作る

```sh
heroku create
```

アプリケーション名はランダムな文字列で作成されるのでメモしておきましょう。以降、便宜的に **_einsteindemo_** と呼ぶことにします。

:coffee: 【例】 https://**_einsteindemo_**.herokuapp.com/

## Einstein アドオンを追加する

```sh
heroku addons:create einstein-vision:starter -a einsteindemo
```

### Account ID を取得する

```sh
heroku config:get EINSTEIN_VISION_ACCOUNT_ID -a einsteindemo
```

あとで使うのでメモしておいてください。

### 非公開鍵を取得する

```sh
heroku config:get EINSTEIN_VISION_PRIVATE_KEY -a einsteindemo
```

あとで使うのでメモしておいてください。

### トークンを取得する

- https://api.einstein.ai/token

以下の情報を入力して **GET TOKEN** ボタンをクリックしてください。

| 項目                  | 値                  |
| :-------------------- | :------------------ |
| Email or Account ID   | 取得した Account ID |
| Private key           | 取得した非公開鍵    |
| Expiration in minutes | 120                 |

あとで使うのでメモしておいてください。
