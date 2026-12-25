---
name: "Next AI Draw.io"
genre: "other"
url: "https://github.com/DayuanJiang/next-ai-draw-io"
repo: "DayuanJiang/next-ai-draw-io"
stars: 37703
forks: 3798
open_issues: 35
size_kb: 14246
language: "TypeScript"
created: "2025-03-23"
updated: "2026-12-25"
archived: false
license: "Apache-2.0"
commits_30d: 31
commits_90d: 100
commit_cadence: "daily"
flags: []
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
risk_notes: ""
sources: ["https://x.com/JackyPengcnm/status/2133548502508605781"]
fetched_at: "2026-12-25T04:27:44.161319+00:00"
---

# Next AI Draw.io

## 出来ること

- 自然文からフローチャート、構成図、シーケンス図などを生成する。draw.ioのキャンバス上で手動編集でき、選択した図形を会話で変更できる。AIによる変更の比較・復元・取り消しに対応し、.drawio、.png、.svg、.drawio.svgで出力できるとREADMEは説明している。

## 目的・背景

- 図形を一つずつ配置する作業を減らし、生成後も編集できる図を作る。AWS、Azure、GCP、Kubernetesのアイコンや、画像・PDF・コードなどを基にした図の作成例が掲載されている。

## 依存関係

- Web版ではモデルプロバイダーを設定できる。MCP経由で利用する場合、READMEの設定例はnpxで@next-ai-drawio/mcp-server@latestを起動する。

## 実行条件

- Web版、Windows・macOS・Linux向けデスクトップ版、AIエージェント向けMCPサーバーが案内されている。READMEによるとオンラインデモには利用制限があり、独自のプロバイダーとAPIキーを設定すると制限を解除できる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 日本語のUIを提供。図の生成・編集に使える自然言語の範囲はREADMEでは明示されていない。（出典: https://github.com/DayuanJiang/next-ai-draw-io）

## 最短手順

- 1. https://next-ai-drawio.jiang.jp/ を開く。
2. チャット欄で、例えば「社員が経費申請し、上長が承認後に経理が支払う。差し戻しも含めたフロー図を作成」と入力する。
3. 生成された図をキャンバスで確認し、必要に応じて図形をドラッグするか、選択して修正を依頼する。
4. .drawioまたは.pngなどで出力する。

## 変更履歴

- 2026-12-25: 初回登録
