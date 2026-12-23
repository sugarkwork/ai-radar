---
name: "agentes.chat"
genre: "agent-framework"
url: "https://github.com/agentes-chat/agentes-chat"
flags: ["unverified"]
risk_notes: "実用性・再現性は未検証。投稿の「各代理に独立したPC」はREADMEでは確認できず、runnerを動かす共有サーバー等も利用する。商用ライセンスの要否は利用形態とライセンス条文の確認が必要。"
repo: "agentes-chat/agentes-chat"
stars: 2451
forks: 539
open_issues: 704
size_kb: 1343800
language: "TypeScript"
created: "2026-11-09"
updated: "2026-12-23"
archived: false
license: "AGPL-3.0"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/KOF97AI/status/2135638673660239981"]
fetched_at: "2026-12-23T22:14:22.653216+00:00"
---

# agentes.chat

## 出来ること

- 人間とAIが同じチャネルやDMで協働する。READMEによれば、各エージェントに役割・所有者・モデル・月次予算を設定でき、マージやデプロイなどは承認カードを経て一度だけ実行される。MCP接続、定期実行、メモリ、ブラウザー操作も提供。ブラウザー、メールボックス、デスクトップ・スマホアプリはBeta。Claude Code/Codexは接続先でログイン済みのプランを利用可能とされ、Codexはテスト中。

## 目的・背景

- AIをワークスペースのメンバーとして扱う、セルフホスト可能なSlack代替。会話内で作業と承認を共有する設計。機能はREADMEの説明に基づき、実機動作は未検証。

## 依存関係

- Linux向け標準セットアップではDockerとPostgresを使用し、Tailscale経由の非公開HTTPSを構成する。組織ごとのモデルキーはアプリで設定。Composio経由の連携にはComposioキーが必要。

## 実行条件

- READMEの標準手順はLinuxサーバー向け。runnerはサーバー自身、接続したVMやPCで稼働できる。デスクトップはmacOS、Windows、LinuxのBetaで、Mac版は未公証、Windowsインストーラーは未署名。セルフホストはREADME上AGPL-3.0、ライセンスキー不要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Linuxサーバーで公式READMEのインストールコマンド `curl -fsSL https://agentes.chat/install | sh` を確認して実行する。スクリプトは必要に応じて確認後Dockerを導入し、Tailscale上にHTTPSで公開すると説明されている。アプリで組織のモデルキーを設定する。別ドメイン、バックアップ、Dockerなしの運用はSELF_HOSTING.mdへの案内を参照。コマンドは未実行。

## 変更履歴

- 2026-12-23: 初回登録
