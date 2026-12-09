# LIFESIZE 公式サイト

`main` ブランチの `docs/` をGitHub Pagesの公開元として使用します。トップは `index.html`、プライバシーポリシーは `privacy.html`、利用規約は `terms.html` です。お問い合わせはトップの `#contact`、特定商取引法に基づく表記は利用規約の `#commerce` にあります。

## 文書の運用

- 個人運営、日本国内向け、問い合わせ窓口は `info@naka-y.com`。問い合わせ記録は対応完了から1年間保存する。法令上省略可能な販売事業者情報は、購入前の請求にも書面または電子メールで遅滞なく開示する。
- 規約とポリシーの適用日は公式サイトの初回公開日。修正時は適用日と変更箇所を確認する。
- Appleの本番アプリ提出時は、App Store Connectのプライバシー申告を、ポリシーと提出するビルドの実際の情報処理に合わせる。

## 承認後の公開設定

承認済みの文書を `main/docs` に反映してから、GitHubの対象リポジトリの **Settings → Pages → Deploy from a branch** にて `main` と `/docs` を選択します。非公開リポジトリからの配信には対応するGitHubプランが必要です。公開方法は利用中のプランに合わせて確定してください。

公開後は以下を確認します。

- トップ `https://yumanakayama.github.io/lifesize-website/`
- お問い合わせ `https://yumanakayama.github.io/lifesize-website/#contact`
- プライバシーポリシー `https://yumanakayama.github.io/lifesize-website/privacy.html`
- 利用規約 `https://yumanakayama.github.io/lifesize-website/terms.html`
- 特定商取引法に基づく表記 `https://yumanakayama.github.io/lifesize-website/terms.html#commerce`

LIFESIZEアプリのリンクは、公開を確認した後、アプリのJavaScriptをビルドする環境で `EXPO_PUBLIC_LIFESIZE_WEBSITE_PUBLISHED=true` を設定すると有効になります。
