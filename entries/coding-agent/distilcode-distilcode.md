---
name: "DistilCode"
genre: "coding-agent"
url: "https://github.com/DistilCode/DistilCode"
flags: ["unverified"]
risk_notes: "READMEは同一モデル・AgencyBench V2タスクで、標準OpenCodeハーネス比77% fewer tokens、66% lower costと記載し、研究へのリンクを示す。投稿者の述べる「Token消費が77%と58%減少」「一部タスクで品質低下」とは比較値・指標の対応をREADMEだけでは確定できず、品質評価の詳細もこの資料からは確認できない。"
repo: "DistilCode/DistilCode"
stars: 9
forks: 1
open_issues: 0
size_kb: 2604
language: "TypeScript"
created: "2026-12-01"
updated: "2026-12-16"
archived: false
license: "MIT"
commits_30d: 2
commits_90d: 2
commit_cadence: "monthly"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/CY160909/status/2136040725737336887"]
fetched_at: "2026-12-24T19:19:46.735675+00:00"
---

# DistilCode

## 出来ること

- ターミナルで使うAIコーディングエージェント。READMEは、完了タスクの記録を要約に置き換えるsmartCompact、タスクごとにモデルクラスを選ぶAutoJev、冗長なシェル出力や検索結果などの圧縮、コードベースのメモリ、待機中にプロンプトキャッシュを維持する機能を説明している。Claude Codeモードも記載されている。

## 目的・背景

- READMEによると、長いコーディング作業では古いファイル読み込みや大量のコマンド出力などがコンテキストに残り、各ターンの入力トークンを増やす。DistilCodeはコンテキスト管理、モデル振り分け、ツールを加えたOpenCodeのフォークとして、コンテキストを整理しトークンと費用を抑えることを目的としている。削減率はREADMEが示す比較結果であり、ここでは独立した実測結果として扱わない。

## 依存関係

- ソースからのインストール要件としてBun 1.3.14以上が記載されている。モデルプロバイダーのAPIキー、またはClaude Codeログインを使う構成がREADMEに記載されている。

## 実行条件

- README記載のソース起動手順は、リポジトリをcloneし、`bun install`の後に`bun dev`を実行する方法。単体バイナリは`bun run --cwd packages/opencode build --single`でビルドし、`packages/opencode/dist/`に出力される。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Bun 1.3.14以上を用意し、`git clone https://github.com/DistilCode/DistilCode.git`、`cd DistilCode`、`bun install`、`bun dev`の順に実行する。

## 変更履歴

- 2026-12-24: 初回登録
