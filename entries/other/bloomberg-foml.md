---
name: "Foundations of Machine Learning (FOML)"
genre: "other"
url: "https://github.com/bloomberg/foml"
repo: "bloomberg/foml"
license: "unknown"
stars: 343
language: "Handlebars"
created: "2018-06-29"
updated: "2026-06-24"
forks: 55
open_issues: 1
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 3242
archived: false
flags: ["unverified"]
risk_notes: "投稿にある「30本の講義動画」およびBloomberg社内で最初に教えられたという説明は、添付READMEでは確認できない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/hol_0x_/status/2137114105722880302"]
fetched_at: "2026-12-27T10:45:34.924556+00:00"
---

# Foundations of Machine Learning (FOML)

## 出来ること

- コースページのテンプレートとデータを使ってWebページをビルドし、GitHub Pages向けにデプロイできる。

## 目的・背景

- READMEは、機械学習コース「Foundations of Machine Learning」のページを編集・再構築・公開するための手順を案内している。

## 依存関係

- README記載のローカルビルド手順ではNode.js 7.x以上が必要。`npm install`でビルドツールを導入する。スタイルにStylus、テンプレートにHandlebarsを使用する。

## 実行条件

- `npm run build-in-place`でインプレースビルドし、`index.html`を開いて確認できる。`./build.sh`では`out/`にビルドする。デプロイ手順は`./deploy.sh`で、GitHub Pagesの`gh-pages`ブランチへビルド結果を反映する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリのルートで`npm install`、続けて`npm run build-in-place`を実行し、生成された`index.html`を開く。

## 変更履歴

- 2026-12-27: 初回登録
