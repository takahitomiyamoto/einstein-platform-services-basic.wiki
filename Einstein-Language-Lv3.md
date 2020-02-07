# Deep Dive

ここまで Einstein Platform Services を試してきましたが、ほぼすべて GUI での操作であり、
実際に裏でどんな API が実行されているのかは隠蔽された状態でした。
今後、Einstein Platform Services を利用したカスタムアプリケーションを開発するためにも具体的な例をいくつか理解しましょう。

## 開発者ガイド

API の仕様は [開発者ガイド](https://metamind.readme.io/docs/intro-to-einstein-language) を参照しましょう。
カスタムアプリケーションを開発するためには、このドキュメントを辞書的に使いこなせるようになる必要があります。
今回はその一部を抜粋してみます。

### データセットの一覧を取得する

```sh
curl -X GET -H "Authorization: Bearer <TOKEN>" -H "Cache-Control: no-cache" https://api.einstein.ai/v2/language/datasets
```

> https://metamind.readme.io/docs/get-all-lang-datasets

### 特定のデータセットを取得する

```sh
curl -X GET -H "Authorization: Bearer <TOKEN>" -H "Cache-Control: no-cache" https://api.einstein.ai/v2/language/datasets/<DATASET_ID>
```

> https://metamind.readme.io/docs/get-a-lang-dataset

### 特定のデータセットから作成したモデルの一覧を取得する

```sh
curl -X GET -H "Authorization: Bearer <TOKEN>" -H "Cache-Control: no-cache" https://api.einstein.ai/v2/language/datasets/<DATASET_ID>/models
```

> https://metamind.readme.io/docs/get-all-lang-models

### 予測結果を取得する

```sh
curl -X POST -H "Authorization: Bearer <TOKEN>" -H "Cache-Control: no-cache" -H "Content-Type: multipart/form-data" -F "modelId=<MODEL_ID>" -F "document=I can't tell you how much fun it was" https://api.einstein.ai/v2/language/sentiment
```

> https://metamind.readme.io/docs/prediction-sentiment

# 演習問題

1. 上記の API をコマンドラインから実行して結果を確認してみましょう。
  - `<TOKEN>` とは、事前準備でメモしておいたトークンのことです。
  - `<DATASET_ID>` とは、データセット一覧から取得できるデータセット ID （数字）のことです。
  - `<MODEL_ID>` とは、モデル一覧から取得できるモデル ID （文字列）のことです。
1. そのモデルが Sentiment API 用なのか、Intent API 用なのかを実行結果から判断するには、どこを見ればよいですか？
1. Scratch 組織を作成した際に追加したカスタムアプリケーション `Einstein Platform Services` から同じ API を実行してみましょう。
  - エラーが発生する場合は、パラメータが不足している可能性があります。開発者ドキュメントを参照し、適切なパラメータを設定してみましょう。
1. 実行結果を Einstein Playground アプリケーションの画面と見比べて、どこがどこに対応するのか考えてみましょう。
---

:point_left:
[前に戻る](https://github.com/takahitomiyamoto/einstein-platform-services-basic/wiki/Einstein-Language-Lv2)
:cloud:
[次に進む](https://github.com/takahitomiyamoto/einstein-platform-services-basic/wiki/Next-Step)
:point_right:
