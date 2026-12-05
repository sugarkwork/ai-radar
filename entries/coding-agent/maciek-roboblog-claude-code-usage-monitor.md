---
name: "Claude Code Usage Monitor"
genre: "coding-agent"
url: "https://github.com/Maciek-roboblog/Claude-Code-Usage-Monitor"
repo: "Maciek-roboblog/Claude-Code-Usage-Monitor"
license: "MIT"
stars: 8814
language: "Python"
created: "2025-06-19"
updated: "2026-07-05"
forks: 460
open_issues: 40
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 866
archived: false
flags: ["unverified"]
risk_notes: "公式のrate_limits取得が古い場合や期限切れの場合はローカル推定値に切り替わる。表示値には信頼度ラベルが付くが、実際の制限値との一致は保証されない。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/h0russs/status/2119458812641886281"]
fetched_at: "2026-11-22T13:39:44.176200+00:00"
---

# Claude Code Usage Monitor

> 出典の確認日時: 2026-11-22 13:39 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- Claude Codeの利用状況をRichのターミナル画面で表示し、公式statuslineのrate_limits取得、JSON等の機械可読な状態出力、利用履歴のローカル保存とCSV/JSONレポート、消費ペースの予測に対応するとREADMEは説明している。公式値とローカル推定値などを区別する信頼度ラベルも出力する。

## 目的・背景

- Claude Codeの利用状況を監視する補助ツール。READMEでは、外部GUI・トレイ・ステータスバー等が--write-stateまたは--once --output jsonを利用する連携境界として案内されている。

## 依存関係

- READMEの導入手順ではuv、pip、pipx等を利用できる。Python 3.9以上のバッジがある。個別の依存パッケージ一覧は提供されたREADME抜粋から確認できない。

## 実行条件

- README記載の実行コマンドはclaude-monitor。--plan、--view、--output、--once、--compact、--write-state、--statusline、--api、--data-paths、--warehouse等のCLI設定がある。--apiは実験的なAnthropic OAuth usage APIを有効にするオプションとして記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- uvを使う場合は「uv tool install claude-monitor」を実行し、続けて「claude-monitor」で起動する。pipの場合は「pip install claude-monitor」の後に同コマンドで起動する。

## 変更履歴

- 2026-12-05: 初回登録
