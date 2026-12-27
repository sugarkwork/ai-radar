---
name: "Hermes Feishu Streaming Card（HFC）"
genre: "agent-framework"
url: "https://github.com/baileyh8/hermes-feishu-streaming-card"
repo: "baileyh8/hermes-feishu-streaming-card"
license: "MIT"
language: "Python"
created: "2026-04-15"
updated: "2026-12-24"
forks: 97
open_issues: 24
commits_30d: 67
commit_cadence: "daily"
commits_90d: 100
size_kb: 29890
archived: false
stars: 723
flags: []
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
risk_notes: ""
sources: ["https://x.com/GitTrend0x/status/2131600013708980392"]
fetched_at: "2026-12-27T14:19:55.283233+00:00"
---

# Hermes Feishu Streaming Card（HFC）

## 出来ること

- Hermes Agent GatewayのFeishu/Lark返信を、継続更新するインタラクティブカードとして表示します。通常の質問は通常カードで扱い、承認や確認が必要な場合はカード上で操作できます。承認・単一選択・複数選択・テキスト入力後の回执や続きの回答も表示します。モデルとツールの実行はHermesが担当し、HFCはカード表示・操作・配信を担当します。

## 目的・背景

- Hermes AgentをFeishu/Larkに接続して使う利用者向けのプラグインです。タスクの状態、実行過程、回答をカードにまとめ、確認操作と結果を会話内で追えるようにします。READMEは、HFCが認可判断を変更しないことも説明しています。

## 依存関係

- README記載の準備条件は、インストール済みのHermes Agent、Python 3.9以降、Hermesに接続済みのFeishu/Larkボット（App ID / App Secret）です。

## 実行条件

- READMEはsidecarのみの実行方式と説明しています。Linuxではsystemd user managerとlingerが利用可能なら常駐サービスを既定で有効化し、条件を満たさない場合は一時起動します。macOSは既定で一時実行です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- macOS/Linuxでは `curl -fsSL https://raw.githubusercontent.com/baileyh8/hermes-feishu-streaming-card/main/install.sh | bash`、Windows PowerShellでは `irm https://raw.githubusercontent.com/baileyh8/hermes-feishu-streaming-card/main/install.ps1 | iex` を実行します。READMEは、インストール後にHermes Gatewayを起動または再起動し、ボットへメッセージを送ってカードが更新されることを確認する手順も案内しています。

## 変更履歴

- 2026-12-27: 初回登録
