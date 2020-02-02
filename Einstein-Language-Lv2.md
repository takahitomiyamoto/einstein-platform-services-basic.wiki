# Eistein Intent API を試してみよう

Einstein Playground で Einstein Intent API を試してみましょう。

## モデルを作成する

Einstein Intent API にはデフォルトのモデルが用意されていないので、自分で用意する必要があります。

### データセットを作成する

今回は、Scratch 組織にある既存のサンプルデータから作ってみましょう。

1. [Einstein Platform] アプリケーション > [Language Model Builder] タブをクリックする。
1. [Model Type] では **Intent** を選択する。
1. [Select an Object] では **Case** を選択する。
1. [What text field you want to classify?] では **Subject** を選択する。
1. [ResWhere are the existing classifications? (picklist/boolean)] では **Case Type** を選択する。
1. [Get File] ボタンをクリックする。
1. バックアップのため [Download] ボタンをクリックする。
1. [Create Dataset] ボタンをクリックする。

### データセットを学習させる

Einstein AI にデータセットを学習させることでモデルが完成します。

1. [Einstein Platform] アプリケーション > [Playground] タブをクリックする。
1. [Intent] タブ > [1. Dataset and Models] タブ > [Labels] タブをクリックする。
1. [Train] ボタンをクリックする。
1. [Models] タブをクリックする。
1. 1 分ごとに [Refresh Models] ボタンをクリックしつつ、進捗が 100% になるまで待つ。

## Hello, World!!

1. [Intent] タブ > [2. Prediction] タブをクリックする。
1. [Pick a Model:] では **Case_Type_by_Subject.csv model** を選択する。
1. [Text:] に **Hello, World!!** と入力する。
1. [Send] ボタンをクリックする。
1. [Response] を確認する。

# 演習問題

- 好きな文字列を 10 パターン入力し、予測結果がどう変わるのか、思うような予測結果になるのかを観察してください。
- [Intent] タブ > [3. Dataset Creation] タブからほかのデータセットをアップロードして、モデルを作成して、予測結果を確かめてみましょう。
  > http://einstein.ai/text/case_routing_intent.csv

---

:point_left:
[前に戻る](https://github.com/takahitomiyamoto/einstein-platform-services-basic/wiki/Einstein-Language-Lv1)
:cloud:
[次に進む](https://github.com/takahitomiyamoto/einstein-platform-services-basic/wiki/Einstein-Language-Lv3)
:point_right:
