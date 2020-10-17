# Salesforce

## Developer edition 環境を入手する

Salesforce の無料の開発環境を入手しましょう。

1. Google Chrome または Firefox を開く。（Internet Explorer は非推奨）
1. [https://developer.salesforce.com/signup](https://developer.salesforce.com/signup) へアクセスする。
1. 必要な情報を入力してサインアップする。
1. 件名「Salesforce へようこそ: アカウントを確認してください」のメールを開いて「アカウントを確認」をクリックする。
1. 好きなパスワードと秘密の質問を設定して「パスワードを変更」をクリックする。
1. 歯車アイコン > 「設定」をクリックする。
1. 左のペインで、「会社の設定」 > 「組織情報」をクリックする。
1. 「編集」をクリックする。
1. 「言語のデフォルト値」を "英語" に変更して「保存」をクリックする。

## Salesforce DX を設定する

所定の Trailhead モジュールを参考に、次の設定を完了してください。

- Dev Hub の有効化
- CLI のインストール
- Dev Hub へのログイン

> [Salesforce DX の設定](https://trailhead.salesforce.com/ja/content/learn/modules/sfdx_app_dev/sfdx_app_dev_setup_dx)

## Scratch 組織を作成する

Scratch 組織を作成しましょう。ついでに追加されたカスタムアプリは後ほど使います。

### Git のバージョンを確認

```sh
git --version
```

- もしエラーが出た場合は、Gitをインストールしてください。 
  - Windows の場合、[こちら](https://github.com/git-for-windows/git/releases/latest)

### カスタムアプリのリポジトリをダウンロード

```sh
git clone https://github.com/takahitomiyamoto/einstein-platform-services.git
```

### フォルダを移動

```sh
cd einstein-platform-services
```

### リポジトリとの接続を解除

```sh
rm -rf .git
```

### Scratch 組織を作成

```sh
sfdx force:org:create -a EinsteinPlatformServices -d 7 -f config/project-scratch-def.json -s -v DevHub
```

### 資源一式をプッシュ

```sh
sfdx force:source:push -u EinsteinPlatformServices
```

### 権限セットをアサイン

```sh
sfdx force:user:permset:assign -n Einstein_Platform_Services -u EinsteinPlatformServices
```

### Scratch 組織にログイン

```sh
sfdx force:org:open -u EinsteinPlatformServices
```

### Einstein Platform Services App

![my app](https://raw.githubusercontent.com/takahitomiyamoto/einstein-platform-services-basic/master/asset/app_image.png)

## Einstein Vision and Language Model Builder をインストールする

Einstein Platform Services で利用する予測モデルを簡単に作成できるアプリを AppExchange から入手しましょう。

- [Einstein Vision and Language Model Builder](https://appexchange.salesforce.com/appxListingDetail?listingId=a0N3A00000Ed1V8UAJ)

次のコマンドを実行して表示される URL に直接アクセスすると簡単にインストールできるので便利です。

### インストールするアプリの ID をセット

```sh
# Winter '21
APP_ID=04t0b000001jm1xAAA
```

- Windows を利用していてこのコマンドでエラーが出る場合は、Git Bashを起動して試してください。

### インストール URL をセット

```sh
INSTANCE_URL=$(sfdx force:org:display -u EinsteinPlatformServices | grep 'Instance Url')
```

### インストールするアプリの ID を表示 （ブラウザへコピペ）

```sh
echo "${INSTANCE_URL}packagingSetupUI/ipLanding.app?apvId=${APP_ID}"
```

1. 作成した Scratch 組織の画面を開いたまま、別タブを開き、この URL にアクセスする。
1. [Install for Admins Only] > [Install] をクリックする。
1. [Yes, grant access to these third-party web sites] をチェックする。
1. [Continue] をクリックする。
1. "Installation Complete!" のメッセージを確認し、[Done] をクリックする。

## Einstein Platform Services Account を設定する

1. アプリケーションランチャーから[Einstein Playground]アプリを開く。
1. [Einstein Admin] タブを開く。
1. [Einstein Platform Account Settings] セクションで Account ID と非公開鍵を設定する。

   | 項目        | 値                                       |
   | :---------- | :--------------------------------------- |
   | Email       | 取得した Account ID                      |
   | Upload File | 取得した非公開鍵 (einstein_platform.pem) |

1. [Save] をクリックする。

---

:point_left:
[前に戻る](https://github.com/takahitomiyamoto/einstein-platform-services-basic/wiki/Prerequisite-Heroku)
:cloud:
[次に進む](https://github.com/takahitomiyamoto/einstein-platform-services-basic/wiki/Einstein-Language)
:point_right:
