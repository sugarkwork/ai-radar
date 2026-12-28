---
name: "AI Color Scope（color-scope）"
genre: "other"
url: "https://github.com/moyu12-ae/color-scope"
repo: "moyu12-ae/color-scope"
license: "MIT"
stars: 12
language: "Python"
created: "2026-12-09"
updated: "2026-12-10"
forks: 0
open_issues: 0
commits_30d: 22
commit_cadence: "daily"
commits_90d: 22
size_kb: 1149
archived: false
flags: ["unverified"]
risk_notes: "README記載の機能・数値例・互換性は作者の説明であり、独立した実機検証は未確認。READMEに記載された実用性や再現性も未確認。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/CY160909/status/2130903257341964393"]
fetched_at: "2026-12-28T04:35:37.859669+00:00"
---

# AI Color Scope（color-scope）

## 出来ること

- READMEによると、画像の色彩分析と2画像の比較、ノード配合に沿った調色、画像と`.cube` 3D LUTの書き出し、HTMLレポートとFFmpeg示波器画像の生成に対応する。CLIとMCP Serverの両形態が説明されている。これらの機能・効果はREADME上の作者の説明で、独立検証は未確認。

## 目的・背景

- 作者は、AI Agent向けに色彩測定と調色の一連の工程を提供し、測定値を使って反復調整できるツールとして説明している。投稿者は、白平衡・曲線・色相などの調整をJSON配合として保存し、別画像で再利用・調整する運用を紹介している。

## 依存関係

- README記載の主な依存・関連技術はOpenColorIO 2.6、NumPy、Pillow、rawpy（LibRaw）、MCP Python SDK。FFmpegは示波器画像生成用の任意依存として挙げられている。

## 実行条件

- READMEの例では`uv run`でCLIを実行し、MCP利用時は対応クライアントにstdioサーバーとして設定する。READMEはOpenColorIO 2.6や複数の画像形式・色空間への対応を説明している。OS別の対応条件や各依存の詳細なバージョン条件はREADMEから確定できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例に沿って、`uv run color-scope analyze photo.jpg --detail compact --format compact-json`で分析する。配合JSONを使う調色例は`uv run color-scope grade photo.jpg --spec recipe.json -o graded.jpg --cube look.cube`。配合をLUTにする例は`uv run color-scope export-lut --spec recipe.json -o look.cube --size 33`。

## 変更履歴

- 2026-12-28: 初回登録
