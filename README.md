# LIFESIZE 公式サイト

`main` ブランチの `docs/` をGitHub Pagesの公開元として使用します。トップは `index.html`、プライバシーポリシーは `privacy.html`、利用規約は `terms.html` です。お問い合わせはトップの `#contact`、特定商取引法に基づく表記は利用規約の `#commerce` にあります。

## 公開前の確認

- LIFESIZEのお問い合わせ窓口として `info@naka-y.com` を使用するか確認する。下書きではADDCOLRで公開されている窓口を使用している。
- 販売事業者の正式名称・所在地・電話番号を確認し、公開する項目と、法令上省略できる場合の開示方法を確定する。開示方式を採用する場合は、購入前の請求に遅滞なく対応できる運用を用意する。
- 適用日、Appleの販売価格、問い合わせ記録および契約・不正防止情報の保持期間を確認し、文面に反映する。
- Supabase、Cloudflare、OpenAI、RevenueCatの本番契約・処理地域と、健康情報の外部処理、国外での取扱いおよび同意文言を確認する。App Storeのプライバシー申告を文面と照合する。

## 承認後の公開設定

承認済みの文書を `main/docs` に反映してから、GitHubの対象リポジトリの **Settings → Pages → Deploy from a branch** にて `main` と `/docs` を選択します。非公開リポジトリからの配信には対応するGitHubプランが必要です。公開方法は利用中のプランに合わせて確定してください。

公開後は以下を確認します。

- トップ `https://yumanakayama.github.io/lifesize-website/`
- お問い合わせ `https://yumanakayama.github.io/lifesize-website/#contact`
- プライバシーポリシー `https://yumanakayama.github.io/lifesize-website/privacy.html`
- 利用規約 `https://yumanakayama.github.io/lifesize-website/terms.html`
- 特定商取引法に基づく表記 `https://yumanakayama.github.io/lifesize-website/terms.html#commerce`

LIFESIZEアプリのリンクは、公開を確認した後、アプリのJavaScriptをビルドする環境で `EXPO_PUBLIC_LIFESIZE_WEBSITE_PUBLISHED=true` を設定すると有効になります。
