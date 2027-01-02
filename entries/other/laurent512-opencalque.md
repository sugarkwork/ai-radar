---
name: "OpenCalque"
genre: "other"
url: "https://github.com/laurent512/opencalque"
repo: "laurent512/opencalque"
license: "MIT"
stars: 214
language: "TypeScript"
created: "2026-10-09"
updated: "2027-01-01"
forks: 33
open_issues: 14
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 54307
archived: false
flags: ["unverified"]
risk_notes: "READMEによるとmacOS/Linux版はメンテナーが実機で試していない。掲載した機能説明は公式READMEの記述であり、独立した動作確認ではない。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/dextune/status/2129893695205838960"]
fetched_at: "2027-01-02T10:41:15.406632+00:00"
---

# OpenCalque

## 出来ること

- 公式READMEでは、建築平面図・レイアウト用の2Dエディターとして、壁、ドア、窓、階段、家具、部屋、面積、立面図、3Dビューなどを扱うと説明されている。図面はプレーンなJSON形式で保存され、CLIやスクリプトから操作できる。MCPクライアントはデスクトップアプリで開いている図面、またはディスク上の図面を編集できる。操作バッチは一括適用または全体失敗となり、検証される。これらはREADMEに記載された機能で、独立した実機検証は行っていない。

## 目的・背景

- READMEは、図面を特定の企業やモデルに依存しないオープンな形式で保持し、人とモデルが同じ編集可能な図面を扱えることを目的として説明している。

## 依存関係

- ソースから実行する場合はNode.js 22以上とpnpm 9が必要とREADMEに記載。デスクトップアプリの補助機能ではClaude、Ollama上のローカルモデル、またはOpenAI互換サービスを利用できるとの記載がある。

## 実行条件

- ブラウザー版はインストール不要で利用できるとREADMEに記載。デスクトップ版はWindows、macOS、Linux向けのリリースを案内している。LinuxのAppImageにはFUSE 2が必要で、Ubuntu 24.04以降で即時終了する場合は `--no-sandbox` で起動する案内がある。メンテナーはmacOS/Linuxビルドを実機で試していないとREADMEに明記している。

対応言語: READMEの言語バッジには英語、フランス語、スペイン語、ドイツ語、中国語、日本語、韓国語、トルコ語が記載されている。どの機能・画面に適用される言語かはREADMEの該当記述だけでは特定できない。（出典: https://github.com/laurent512/opencalque）
日本語対応: READMEの言語バッジに日本語が含まれる。ただし対象機能や翻訳範囲は記載箇所から不明。（出典: https://github.com/laurent512/opencalque）

## 最短手順

- ブラウザーでは https://opencalque.com を開く。デスクトップ版は公式リリースページ https://github.com/laurent512/opencalque/releases/latest からOS向けビルドを取得する。ソースからはリポジトリをcloneし、`pnpm install` の後に `pnpm dev`（デスクトップ）または `pnpm dev:web`（ブラウザー版）を実行する。

## 変更履歴

- 2027-01-02: 初回登録
