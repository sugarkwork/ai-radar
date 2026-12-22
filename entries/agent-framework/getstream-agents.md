---
name: "Stream Agents"
genre: "agent-framework"
url: "https://github.com/GetStream/Agents"
license: "Apache-2.0"
repo: "GetStream/Agents"
stars: 8254
forks: 712
open_issues: 107
size_kb: 325656
language: "Go"
created: "2025-08-11"
updated: "2026-12-21"
archived: false
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係・実行条件。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/hsianghui/status/2134879655803126098"]
fetched_at: "2026-12-21T16:40:47.495945+00:00"
---

# Stream Agents

## 出来ること

- Go製バックエンドでテキスト・音声・動画エージェントを構築するフレームワーク。READMEでは、知識、スキル、ルーティング、コネクター、サンドボックス、ツール、MCP、テレフォニー、メモリ、利用額制限、シミュレーション、監視などを機能として挙げています。これらの説明はREADMEの記載であり、独立した性能・効果の検証結果ではありません。

## 目的・背景

- READMEは、エージェントをフォルダー構成とYAMLで定義し、SDKでチャット・音声クライアントや状態を扱い、各種コンポーネントを統合する設計を説明しています。また、モデル切り替えや利用額管理を支援することを目的として述べています。

## 依存関係

- READMEには、実行時の依存パッケージや依存バージョンの一覧は記載されていません。

## 実行条件

- READMEには、CLIを使う手順として `curl -fsSL https://getstream.io/cli.sh | bash` と `getstream agents init my-agent --template text` を掲載しています。生成後は `getstream agents test my-agent` でテストする手順です。OSや必要なランタイムの詳細はREADMEに記載されていません。

対応言語: READMEに記載されたサーバーSDKの言語はPython、Node、Go、Ruby、PHP、.NET、Rust。クライアントSDKはSwift、Kotlin、React、Flutter、React Native。自然言語の入力・出力対応範囲はREADMEから確認できない。（出典: https://github.com/GetStream/Agents）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README掲載の手順: 1) `curl -fsSL https://getstream.io/cli.sh | bash` でCLIを導入する。2) `getstream agents init my-agent --template text` でエージェントのフォルダーを作成する。3) `getstream agents test my-agent` でテストする。これは公式READMEに記載された手順で、ここでは実用性や再現性を独立確認していません。

## 変更履歴

- 2026-12-22: 初回登録
