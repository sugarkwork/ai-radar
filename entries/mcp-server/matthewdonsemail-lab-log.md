---
name: "log"
genre: "mcp-server"
url: "https://github.com/matthewdonsemail-lab/log"
repo: "matthewdonsemail-lab/log"
license: "MIT"
stars: 103
language: "TypeScript"
created: "2026-09-12"
updated: "2026-11-29"
forks: 12
open_issues: 36
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 488633
archived: false
flags: []
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
risk_notes: ""
sources: ["https://x.com/hegdedarsh/status/2127253146225238200"]
fetched_at: "2026-11-30T05:37:11.441037+00:00"
---

# log

## 出来ること

- READMEによると、X、Discord、Slack、Instagram、Reddit、LinkedInなどの自分のアカウントで、DM・グループチャット・返信・通知を読み、返信案を作成できます。承認後のメッセージ送信、返信、いいね、フォロー、リアクション、音声メッセージにも対応すると説明されています。Claude Code、Codex、Cursor、Hermes、OpenCode、ChatGPT、Claude、Grokなどから利用でき、CLIとMCPサーバーを提供します。これらはREADME記載の機能で、独立した実機検証ではありません。

## 目的・背景

- 自分が普段使うSNSアカウントのやり取りを、端末またはAIエージェントから扱うためのツールです。READMEでは、送信前に利用者が承認し、変更を伴うコマンドは`--live`を付けるまでdry runになると説明しています。

## 依存関係

- READMEのインストーラーは、プラットフォームエンジンに必要なPythonと依存物を導入すると説明しています。Bunが既にある場合は`bun add -g @listeningkit/log`でコマンドのみを導入する手順も記載されています。

## 実行条件

- README記載の導入方法はmacOS/Linux向けシェルスクリプト、またはWindows PowerShell向けスクリプトです。利用には自分の各SNSアカウントへのサインインが必要です。設定は`~/.logCli/.env`、セッションとメッセージは`~/.logCli`に保存するとREADMEは説明しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- macOS/Linuxでは`curl -fsSL https://log.listeningkit.com/install.sh | sh`、Windowsでは`irm https://log.listeningkit.com/install.ps1 | iex`で導入する手順がREADMEにあります。続いて`log launch --setup`でプラットフォームを選び、各自のアカウントにサインインします。Claude Codeとの接続例は`claude mcp add log -- logMcp`です。

## 変更履歴

- 2026-12-04: 初回登録
