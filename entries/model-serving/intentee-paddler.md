---
name: "Paddler"
genre: "model-serving"
url: "https://github.com/intentee/paddler"
repo: "intentee/paddler"
stars: 1703
forks: 98
open_issues: 30
size_kb: 17442
language: "Rust"
created: "2024-04-27"
updated: "2026-11-27"
archived: false
license: "Apache-2.0"
commits_30d: 19
commits_90d: 100
commit_cadence: "weekly"
flags: []
type: "repo"
added: "2026-12-20"
first_seen: "2026-12-20"
risk_notes: ""
sources: ["https://x.com/ai_hakase_/status/2134652551026950580"]
fetched_at: "2026-12-20T21:17:42.164544+00:00"
---

# Paddler

## 出来ること

- llama.cppを内蔵したLLM推論、負荷分散、トークン・埋め込み生成を提供する。READMEではエージェントの動的追加、リクエストのバッファリング、モデルの動的切り替え、管理画面、可観測性メトリクスを説明している。

## 目的・背景

- 自社インフラでLLMを運用したい製品チームやLLMOpsチーム向け。balancerがリクエストを分配し、agentのslotがトークンや埋め込みを生成する。

## 依存関係

- 推論には内蔵のllama.cppを使用する。ソースからのビルドに必要なRustの最低対応バージョンは1.88.0。

## 実行条件

- GitHub Releasesからバイナリを取得するか、ソースからビルドしてpaddlerコマンドを利用可能にする。READMEではCLIとベータ版デスクトップアプリを紹介している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. バイナリを取得して配置する。
2. `paddler balancer --inference-addr 127.0.0.1:8061 --management-addr 127.0.0.1:8060 --web-admin-panel-addr 127.0.0.1:8062` を実行する。
3. 別の端末で `paddler agent --management-addr 127.0.0.1:8060 --slots 4` を実行する。
4. 管理画面でモデルを追加・設定し、推論を試す。

## 変更履歴

- 2026-12-20: 初回登録
