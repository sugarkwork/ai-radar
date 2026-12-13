---
name: "claude-usage"
genre: "other"
url: "https://github.com/phuryn/claude-usage"
repo: "phuryn/claude-usage"
stars: 2354
forks: 417
open_issues: 20
size_kb: 8071
language: "Python"
created: "2026-04-07"
updated: "2026-12-01"
archived: false
license: "MIT"
commits_30d: 72
commits_90d: 77
commit_cadence: "daily"
flags: []
type: "repo"
added: "2026-12-13"
first_seen: "2026-12-13"
risk_notes: ""
sources: ["https://x.com/awe0_io/status/2121427031246422429"]
fetched_at: "2026-12-13T06:32:19.766911+00:00"
---

# claude-usage

## 出来ること

- Claude CodeとOpenAI Codexのローカル利用ログから、トークン数、モデル、セッション、プロジェクト、推定API費用をダッシュボードまたはターミナルに表示する。WebアプリとVS Code拡張を提供。Claude CodeのCLI・VS Code拡張・Claude Code経由のDispatched Codeセッション、およびローカルログがあるCodex CLIセッションを対象とする。Coworkセッションはサーバー側で実行されローカルJSONL記録がないため対象外。

## 目的・背景

- 作者のREADMEは、Pro／Max利用者向けの進捗表示を含め、利用状況の全体像を把握する用途として説明している。使用データはダッシュボードを実行するマシンに保持されるとREADMEに記載。一方、VS Code拡張は匿名のサイドバー表示イベントを送信し、オプトアウト可能とされる。

## 依存関係

- READMEによるとPython標準ライブラリのみを使用し、サードパーティの実行時パッケージは不要。WebダッシュボードではChart.jsをCDNから読み込む。Docker利用時はDockerが必要。

## 実行条件

- README記載の要件はPython 3.8以上。ローカルのClaude CodeまたはCodexログがある場合に該当データを読み取る。既定ではClaude Codeのprojectsディレクトリ、XcodeのClaude連携ディレクトリ、Codexのsessionsディレクトリを走査する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- WindowsではREADMEの手順に従い、`git clone https://github.com/phuryn/claude-usage`、`cd claude-usage`、`python cli.py dashboard` の順に実行する。macOS／Linuxでは `python3 cli.py dashboard` を使う。Homebrew、uv tool、pipx、Dockerによる導入手順もREADMEに記載されている。

## 変更履歴

- 2026-12-13: 初回登録
