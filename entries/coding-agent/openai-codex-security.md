---
name: "Codex Security"
genre: "coding-agent"
url: "https://github.com/openai/codex-security"
repo: "openai/codex-security"
license: "Apache-2.0"
stars: 14530
language: "TypeScript"
created: "2026-07-13"
updated: "2026-12-01"
forks: 1164
open_issues: 246
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 94470
archived: false
flags: ["unverified"]
risk_notes: "GitHub Actionsの例ではスキャンごとの推定上限を5ドルとしているが、処理中のリクエストで上限を超える場合がある。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/RealMarvelX/status/2120439968631820683"]
fetched_at: "2026-12-02T05:56:50.186088+00:00"
---

# Codex Security

## 出来ること

- READMEによると、リポジトリ、指定パス、Git変更をスキャンし、候補の検証、パッチ生成、修正確認を行える。スキャン結果の保存・閲覧、重大度評価、担当者候補の提案、SARIF・JSON・CSVへの出力や外部サービス連携にも対応する。

## 目的・背景

- コードの脆弱性を発見し、調査・修正するためのセキュリティワークフローを提供する。Codex内での利用に加え、CLIやTypeScript SDK、GitHub Actionによる自動化手段を案内している。

## 依存関係

- CLIのREADME記載の実行条件はNode.js 22.13.0以上の22系、またはNode.js 24系・26系とPython 3.10以上。Python 3.10ではtomliも必要。

## 実行条件

- CLIはnpmでグローバルインストールするかnpxで実行できる。スキャンにはログインが必要で、CIではスキャンプロセスの環境変数にOPENAI_API_KEYまたはCODEX_API_KEYを設定する。Codex内で利用する場合は、対象リポジトリを開いたCodexセッションでCodex Securityプラグインを有効にする。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のCLI手順は、`npm install --global @openai/codex-security`、`cs login`、対象リポジトリで`cs scan .`の順。完了後、ターミナルに表示されるREPORTのMarkdownファイルを開いて結果と除外範囲を確認する。

## 変更履歴

- 2026-12-04: 初回登録
