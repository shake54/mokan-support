# mokan Support Site

このリポジトリは、mokan のサポートページ、プライバシーポリシー、利用規約を GitHub Pages で公開するためのものです。

## 公開URL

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
Gemfile
index.md
privacy.md
terms.md
support.md
404.md
_layouts/default.html
assets/style.css
.gitignore
```

## GitHub Pages の公開手順

1. このファイル一式を `shake54/mokan-support` リポジトリへ push します。
2. GitHub のリポジトリ画面で `Settings` を開きます。
3. `Pages` を開きます。
4. `Build and deployment` の source を `Deploy from a branch` にします。
5. Branch を `main`、folder を `/root` にします。
6. 公開後、各URLをPCとiPhoneから確認します。

## App Store Connect とアプリに設定するURL

```text
Support URL:
https://shake54.github.io/mokan-support/support/

Privacy Policy URL:
https://shake54.github.io/mokan-support/privacy/

Terms URL:
https://shake54.github.io/mokan-support/terms/
```

## 2026年7月31日の修正方針と実装照合

現行のmokanアプリソース、リリース仕様、App Storeのプライバシー申告方針と公開文書を照合し、次の方針で修正済みです。

- 公開文書では、Release/TestFlightで実際に提供する操作だけを案内する
- 既存のreadyなiCloudデータを端末データで置換する操作と、アプリ内からのiCloud全削除は案内しない
- iCloud同期オフ時のデータ保持は、直接のCloud→localコピーではなく、`.mokanbackup` の外部保存、再起動後のlocal復元として説明する
- iCloud同期オフ、端末へのデータ引き継ぎ、AppleのiCloudストレージ管理による削除を別の操作として明確に区別する
- App Storeの「アプリのプライバシー」は「開発者がアプリから収集するデータはない」とし、Appleの各サービスによる取り扱いと任意の問い合わせはプライバシーポリシー本文で補足する

上記に加えて、次の既存内容を現行実装と照合しています。

- iCloud同期は実装済みで、初期状態はオフ
- CloudKitプライベートデータベースの同期対象と端末内のみのデータ
- 同期開始時に既存データを自動統合・自動置換しないこと
- `.mokanbackup` の対象、全置換復元、アプリ独自の暗号化を行わないこと
- Markdown書き出しは閲覧・共有用で、写真を含まず復元できないこと
- Foundation ModelsによるオンデバイスAI、住所・カスタム項目を含む実際の参照範囲、履歴・メモ保存の挙動
- 音声入力はAppleのSpeechフレームワークを使い、常時オンデバイス認識を必須にしていないこと
- 写真選択、外部アプリ、クリップボード、ローカル通知の取り扱い
- 4つの非消耗型アプリ内課金と購入復元
- 広告、トラッキング、アナリティクスSDK、クラッシュレポートSDK、開発者バックエンドがないこと
- ユーザーのApple設定により、Apple経由の診断情報・集計情報が開発者へ提供される場合があること
- GitHub Pagesによるサポートサイトのホスティング

アプリ側の実装を変更した場合は、同時に `privacy.md`、`support.md`、`terms.md` の該当箇所と最終更新日を見直してください。

## 表示価格の方針

公開文書には固定価格を記載せず、App Storeに表示されるローカライズ済み価格を正本とします。商品構成や無料上限を変更した場合は、FAQと利用規約を更新します。

## オープンソースライセンスの管理方針

mokanで使用しているオープンソースソフトウェアのライセンス情報は、Webサイトではなく、アプリ内の「設定 > オープンソースライセンス」に掲載します。

新しいライブラリを追加した場合は、アプリ内のライセンス一覧とライセンス本文を更新します。Webサイト側にはライセンス本文を掲載しません。

## リリース前チェック

- [x] 公開文書のソースを2026年7月31日時点のアプリ仕様と照合した
- [ ] 修正内容をGitHubへ反映し、公開ページの表示とリンクを確認した
- [ ] Release Archive上でサポート、プライバシー、利用規約の各リンクを実機確認した
- [ ] App Store ConnectのApp Privacy回答と `privacy.md` を一致させた
- [ ] CloudKit Production、StoreKit商品、権限表示の実機動作を確認した
- [ ] アプリ内のAI参照情報の説明が、住所およびカスタム項目の実際の参照範囲と一致している
- [ ] お問い合わせメールの保存・削除運用が `privacy.md` の説明と一致している
- [ ] アプリ内のオープンソースライセンスがRelease Archiveの依存関係と一致している
- [ ] 法令・契約面について必要な確認を完了した

## ローカル確認

RubyとBundlerが利用できる環境では、次のコマンドで依存関係を導入し、静的サイトを生成できます。

```sh
bundle install
bundle exec jekyll build
```

生成後は、少なくともトップ、FAQ、プライバシーポリシー、利用規約、404ページ、メールリンク、内部リンクを確認してください。
