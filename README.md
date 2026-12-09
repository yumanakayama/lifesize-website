# LIFESIZE 公式サイト

`main` ブランチの `docs/` をGitHub Pagesの公開元として使用します。トップは `index.html`、プライバシーポリシーは `privacy.html`、利用規約は `terms.html` です。お問い合わせはトップの `#contact`、特定商取引法に基づく表記は利用規約の `#commerce` にあります。

## 文書の運用

- 個人運営、日本国内向け、問い合わせ窓口は `info@naka-y.com`。問い合わせ記録は対応完了から1年間保存する。法令上省略可能な販売事業者情報は、購入前の請求にも書面または電子メールで遅滞なく開示する。
- 規約とポリシーの適用日は公式サイトの初回公開日。修正時は適用日と変更箇所を確認する。

## 本番アプリ提出前の確認事項

- App Store ConnectのLIFESIZEではプライバシー申告が未入力。提出時に、健康・フィットネス、写真、その他のユーザコンテンツ、ユーザID、購入履歴など、端末外に送信して保持されるデータの種類と用途を、実際の処理に合わせて申告する。
- HealthKit由来の歩数を利用するAI診断とバックアップについて、各処理先の役割・利用目的と実際の契約条件を [Apple Developer Program契約](https://developer.apple.com/support/terms/apple-developer-program-license-agreement/) の3.3.3 Hに照らして確認する。国外での処理に関しては、適用される契約、処理国、相当措置または本人への情報提供・同意の根拠も確認する。
- 利用者がデータを渡す前にプライバシーポリシーを読めること、HealthKitの許可画面で利用目的が伝わること、バックアップの同意前に委託先が分かること、バックアップの同意を容易に撤回できることを確認する。

## 承認後の公開設定

承認済みの文書を `main/docs` に反映してから、GitHubの対象リポジトリの **Settings → Pages → Deploy from a branch** にて `main` と `/docs` を選択します。非公開リポジトリからの配信には対応するGitHubプランが必要です。公開方法は利用中のプランに合わせて確定してください。

公開後は以下を確認します。

- トップ `https://yumanakayama.github.io/lifesize-website/`
- お問い合わせ `https://yumanakayama.github.io/lifesize-website/#contact`
- プライバシーポリシー `https://yumanakayama.github.io/lifesize-website/privacy.html`
- 利用規約 `https://yumanakayama.github.io/lifesize-website/terms.html`
- 特定商取引法に基づく表記 `https://yumanakayama.github.io/lifesize-website/terms.html#commerce`

LIFESIZEアプリのリンクは、公開を確認した後、アプリのJavaScriptをビルドする環境で `EXPO_PUBLIC_LIFESIZE_WEBSITE_PUBLISHED=true` を設定すると有効になります。
