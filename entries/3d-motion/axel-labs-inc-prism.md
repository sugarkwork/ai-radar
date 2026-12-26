---
name: "Axel Prism"
genre: "3d-motion"
url: "https://github.com/axel-labs-inc/prism"
repo: "axel-labs-inc/prism"
license: "MIT"
stars: 18
language: "HTML"
created: "2026-12-14"
updated: "2026-12-21"
forks: 4
open_issues: 0
commits_30d: 27
commit_cadence: "daily"
commits_90d: 27
size_kb: 31866
archived: false
flags: []
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
risk_notes: ""
sources: ["https://x.com/ai_hakase_/status/2133065336916181161"]
fetched_at: "2026-12-26T05:07:15.448688+00:00"
---

# Axel Prism

## 出来ること

- READMEによると、MoE／hybrid-attention LLMのトークン経路、ルーターロジット、アテンション、活性化、記録済み重みタイルなどをブラウザ上で3D表示し、SSE／HTTPのライブ接続または `tokens-v1` JSONトレースから探索できる。ステップやレイヤーを選び、トークン経路や複数ステップの差を調べる操作例も掲載されている。

## 目的・背景

- READMEは、LLM推論の内部状態とテレメトリを3Dで調べる「microscope and telemetry explorer」と説明している。掲載されたモデル対応やトレース内容はREADME上の説明であり、独立した実機検証結果ではない。

## 依存関係

- READMEのQuickstartは「Zero dependencies」と記載。ソースから起動する場合はNode.js 20以上が必要とされている。

## 実行条件

- README記載の起動方法は `npx axel-prism --open`（Node.js 20以上）または、リポジトリをcloneして `node server.mjs`。`npx axel-prism --mock --open` でmockのSSEテレメトリを表示する例もある。READMEは、リリースにオフライン用HTMLバンドルがあるとも案内している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Node.js 20以上の環境で `npx axel-prism --open` を実行する。ソースから試す場合はリポジトリをcloneし、ディレクトリ内で `node server.mjs` を実行する。起動後は `/` キーでステップ検索、Spaceで一時停止、`G`でガイドツアーを開く操作例がREADMEにある。

## 変更履歴

- 2026-12-26: 初回登録
