---
name: "DiffJury"
genre: "coding-agent"
url: "https://github.com/raihankhan-rk/diffjury"
repo: "raihankhan-rk/diffjury"
license: "unknown"
stars: 9
language: "TypeScript"
created: "2026-09-17"
updated: "2026-09-22"
forks: 2
open_issues: 2
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 196
archived: false
flags: ["unverified"]
risk_notes: "ライセンスはGitHub APIでunknown。READMEには「Demo app for TypeSafe Jev」とあるが、利用許諾条件は確認できない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/GitTrend0x/status/2135005221445091352"]
fetched_at: "2026-12-21T16:42:34.180123+00:00"
---

# DiffJury

## 出来ること

- READMEによると、公開GitHub PRのURLを入力してAnalyzeを実行すると、PRのタイトル・本文・差分・貢献者情報を取得し、TypeSafe JevのsystemOne判定を実行する。リスクスコア、レビュー深度、設計・セキュリティ確認の要否、テスト不足、影響範囲、判定などを表示する。大きなPRはJevの約32k/64kトークン制限に合わせてローカルで短縮し、小さなPRはコンテキストを維持するとREADMEに記載されている。これらはREADME上の機能説明であり、独立した性能・精度評価ではない。

## 目的・背景

- READMEでは、PRがリスクを伴うかをJevで判定し、長い文章を生成せずリスク項目と判定を提示するデモアプリとして説明されている。

## 依存関係

- README記載の構成はNext.js 15 App Router、TypeScript、Tailwind、`@typesafe-ai/sdk`。Jevの呼び出しはサーバー側の`POST /api/analyze`で行う。TypeSafe APIキーが必要で、公開PR取得には任意でGitHubトークンを使える。

## 実行条件

- READMEのローカル手順は`npm install`、`.env.example`を`.env.local`へコピーして`TYPESAFE_API_KEY`を設定し、`npm run dev`を実行すること。`GITHUB_TOKEN`は任意。READMEには本番ローカル実行として`npm run build`と`npm run start`も記載。APIは公開GitHubリポジトリのPRのみを対象とし、ユーザーOAuthは使わない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. リポジトリを取得し、`npm install`を実行する。
2. `.env.example`を`.env.local`へコピーし、サーバー用の`TYPESAFE_API_KEY`を設定する。必要なら`GITHUB_TOKEN`も設定する。
3. `npm run dev`を実行し、画面で公開GitHub PRのURLを入力してAnalyzeを押す。

## 変更履歴

- 2026-12-22: 初回登録
