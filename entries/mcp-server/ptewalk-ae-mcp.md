---
name: "ae-mcp"
genre: "mcp-server"
url: "https://github.com/ptewalk/ae-mcp"
repo: "ptewalk/ae-mcp"
license: "MIT"
stars: 4
language: "Rust"
created: "2026-12-22"
updated: "2026-12-23"
forks: 0
open_issues: 0
commits_30d: 10
commit_cadence: "weekly"
commits_90d: 10
size_kb: 225
archived: false
flags: []
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
risk_notes: ""
sources: ["https://x.com/ichigoro_15/status/2136749195180536230"]
fetched_at: "2026-12-26T10:10:12.199183+00:00"
---

# ae-mcp

## 出来ること

- After EffectsをAIアシスタントに接続するMCPサーバー。READMEは、プロジェクトやコンポジション、レイヤー、キーフレーム、エフェクト、テキスト、3Dカメラ・ライト、レンダーキューなどを扱う17 MCPツールと217操作を挙げている。音声解析、フレーム・プレビュー出力、式の検査、動画レンダリング機能も記載されている。

## 目的・背景

- READMEでは、プロンプトから編集可能なAfter Effectsのモーショングラフィックスを構築する用途を掲げている。投稿者は、Astraに音と映像を理解させてレイヤーとキーフレームで構成した18秒の例を紹介している。作成例と効果は投稿者の申告で、独立した動作確認はない。

## 依存関係

- READMEによると、Rust製の単一バイナリで、Node.jsやPythonの実行環境依存はない。利用にはAdobe After EffectsとAIアシスタントが必要。音声解析はRustの`symphonia`を使い、READMEはPythonやFFmpegが不要としている。

## 実行条件

- README記載ではAfter Effects 2024–2027+、WindowsおよびmacOSが対象。ソースからビルドする場合はWindows/macOSとRust 1.80以上が必要。Windows x86_64向けのビルド済みアーカイブも案内されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順は、GitHub ReleasesからWindows x86_64版を取得するか、Windows/macOSで`git clone https://github.com/ptewalk/ae-mcp.git`、`cargo build --release`を実行。続けて`ae-mcp install`でAfter Effectsブリッジを導入し、After Effectsを再起動してWindow → Extensions → AE MCP Bridgeを開く。Codexの場合は`ae-mcp configure --client codex --ae-version 2027 --write`で設定を作成する例が示されている。

## 変更履歴

- 2026-12-26: 初回登録
