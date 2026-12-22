---
name: "Moli"
genre: "coding-agent"
url: "https://github.com/lexmount/moli"
repo: "lexmount/moli"
license: "Apache-2.0"
stars: 25395
language: "Rust"
created: "2026-08-10"
updated: "2026-12-22"
forks: 755
open_issues: 1385
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 200415
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/Manorgw/status/2135270361897837022"]
fetched_at: "2026-12-22T21:41:24.877155+00:00"
---

# Moli

## 出来ること

- READMEの説明では、MoliはAIエージェント向けheadlessブラウザで、CLI、CDP、WebDriver Classic、WebDriver BiDiから利用できる。DOMやJavaScriptの操作、ページ取得、検索、自動化に対応するとしている。レイアウトや描画は要求時に実行する設計で、スクリーンショットやPDF出力にはレイアウトを有効にする。

## 目的・背景

- READMEは、ブラウザ自動化では常時の視覚描画が不要なタスクも多いとして、DOM・スタイル状態を基点にし、必要に応じてレイアウトや描画を行う設計を説明している。リソース効率や速度に関する説明はプロジェクト側の主張であり、独立した比較測定はこの資料から確認していない。

## 依存関係

- PlaywrightからCDP接続する例ではNode.jsのPlaywrightを使用する。CLIの直接インストール例はLinux/macOS向けシェルスクリプトとWindows向けPowerShellを案内している。その他の依存条件は提示されたREADME部分から確認できない。

## 実行条件

- READMEにはLinux、macOS、Windowsをサポートするとある。直接インストール後、ページ取得は `moli fetch --dump markdown --wait done https://example.com`、自動化サーバーは `moli serve` で起動する例がある。スクリーンショットやPDFには `--layout` を付ける。

対応言語: 不明（確認資料に明記なし）。
日本語対応: README自体には日本語翻訳がある。ウェブページ取得・自動化の機能が日本語の入力・出力に対応するかは提示資料から確認できない。（出典: https://github.com/lexmount/moli）

## 最短手順

- README記載のLinux/macOS向けインストール例: `curl --proto '=https' --tlsv1.2 -fsSL https://github.com/lexmount/moli/releases/latest/download/moli-installer.sh | sh`。WindowsではPowerShellで `powershell -ExecutionPolicy ByPass -c "irm https://github.com/lexmount/moli/releases/latest/download/moli-installer.ps1 | iex"`。ページ取得例: `moli fetch --dump markdown --wait done https://example.com`。自動化サーバーは `moli serve` で起動する。

## 変更履歴

- 2026-12-22: 初回登録
