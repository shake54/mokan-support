# mokan Support Site

このリポジトリは、mokan のサポートページ、プライバシーポリシー、利用規約を GitHub Pages で公開するためのものです。

## 想定URL

GitHub Pages を有効にした場合、通常は以下のURLで公開されます。

```text
https://shake54.github.io/mokan-support/
```

リポジトリURL:

```text
https://github.com/shake54/mokan-support
```

## ファイル構成

```text
_config.yml
index.md
privacy.md
terms.md
support.md
404.md
_layouts/default.html
assets/style.css
```

## GitHub Pages の公開手順

1. このファイル一式を `shake54/mokan-support` リポジトリへ push します。
2. GitHub のリポジトリ画面で `Settings` を開きます。
3. `Pages` を開きます。
4. `Build and deployment` の source を `Deploy from a branch` にします。
5. Branch を `main`、folder を `/root` にします。
6. 数分後、以下のURLで公開されます。

```text
https://shake54.github.io/mokan-support/
```

## App Store Connect に設定するURL

公開後、App Store Connect には以下を設定する想定です。

```text
Privacy Policy URL:
https://shake54.github.io/mokan-support/privacy/

Support URL:
https://shake54.github.io/mokan-support/support/
```

## オープンソースライセンスの管理方針

mokanで使用しているオープンソースソフトウェアのライセンス情報は、Webサイトではなく、アプリ内の「設定 > オープンソースライセンス」に掲載します。

新しいライブラリを追加した場合は、アプリ内のライセンス一覧とライセンス本文を更新します。

Webサイトには、オープンソースライセンス本文を掲載しません。Webサイト側に `licenses.md` は置かず、ナビゲーションにもライセンスページへのリンクを表示しません。

## リリース前チェック

- [ ] プライバシーポリシーの内容が実際のアプリ仕様と一致している
- [ ] iCloud同期の実装状態が説明と一致している
- [ ] AI機能の実装状態が説明と一致している
- [ ] アプリ内課金の仕様が説明と一致している
- [ ] 利用規約の内容を確認した
- [ ] アプリ内の「設定 > オープンソースライセンス」が実際の依存関係と一致している
- [ ] App Store Connect のプライバシー回答と privacy.md の内容が矛盾していない

## 注意

本リポジトリの文書は mokan の現行仕様に基づく下書きです。公開前に、実際のアプリ仕様、利用ライブラリ、App Store Connect のプライバシー回答、適用法令に照らして最終確認してください。
