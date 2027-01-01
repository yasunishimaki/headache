# 頭痛と仕事の勉強会 募集ページ

2027年2月21日（日）に開く「頭痛と仕事の勉強会」の募集ページです。

- ページ本体: `public/index.html`
- 公開先: https://headache.cda-y.com/
- 公開の仕組み: Cloudflare Workers（zutu-sigoto-peerlearning）が、このリポジトリの main を取り込んで `public/` を配信します（設定は `wrangler.jsonc`）。

ページを直すときは `public/index.html` を書き換えて main にプッシュすると、自動で公開に反映されます。
