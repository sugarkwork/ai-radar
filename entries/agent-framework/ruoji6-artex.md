---
name: "ARTEX"
genre: "agent-framework"
url: "https://github.com/RuoJi6/ARTEX"
repo: "RuoJi6/ARTEX"
flags: ["unverified"]
risk_notes: "READMEは企業の許可を得たセキュリティテストと研究学習に用途を限定するよう注意している。実用性と再現性は独立確認していない。"
stars: 4220
forks: 2423
open_issues: 101
size_kb: 11626
language: "Go"
created: "2026-10-09"
updated: "2026-12-20"
archived: false
license: "AGPL-3.0"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/wquguru/status/2134189495750713407"]
fetched_at: "2026-12-22T12:30:38.726760+00:00"
---

# ARTEX

## 出来ること

- 公式READMEはARTEXを「AI 自主渗透测试系统（Go 后端 + Next.js 前端）」と説明し、資産の探索、タスク実行、検出結果や資産の表示、操作承認などの画面を紹介している。ScopeSentryから資産データを同期し、ARTEXの資産グラフに取り込む手順も記載されている。これらはREADME上の説明であり、独立した性能評価ではない。

## 目的・背景

- READMEには、ScopeSentryの資産データを取り込んで重複収集を省くこと、オンラインDemoを模擬データで動かし実スキャンを行わないことが説明されている。セキュリティテストは企業の許可を得た対象に限るようREADMEが注意している。

## 依存関係

- READMEによると、通常の導入ではPostgreSQLが必要で、探索にはLLMの設定が必要。`ANTHROPIC_API_KEY`または`OPENAI_API_KEY`を使うか、UIから設定できる。Docker Compose構成にはPostgreSQL、docker-socket-proxy、ARTEX、ARTEX Gatewayが含まれる。

## 実行条件

- README記載のDockerイメージはlinux/amd64とlinux/arm64対応。ソースからのビルド手順はGoと、静的フロントエンド生成用のNode.js/npmを使う。オンラインDemoはNode.js 22.x、`NEXT_PUBLIC_MOCK=1`で構築し、Go・PostgreSQL・モデルキーを必要としない模擬データ専用構成とされる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの推奨手順は、リポジトリをcloneして`cd ARTEX`の後、`./install.sh`を実行すること。Dockerで非対話インストールする場合は`./install.sh --docker --yes`。導入後はREADME記載のアドレスで`/setup`を開いて管理者パスワードを設定する。Docker Composeを手動利用する場合は`.env.example`を`.env`へコピーし、`POSTGRES_PASSWORD`、`ARTEX_HOST_DATA_DIR`、`ARTEX_GATEWAY_TOKEN`を設定して`docker compose up -d`を実行する。いずれもREADME記載の手順であり、ここでは実行していない。

## 変更履歴

- 2026-12-22: 初回登録
