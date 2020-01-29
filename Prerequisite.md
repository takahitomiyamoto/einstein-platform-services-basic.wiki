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

:coffee: https://**_einsteindemo_**.herokuapp.com/

## Einstein アドオンを追加する

```sh
heroku addons:attach -a einsteindemo
```
