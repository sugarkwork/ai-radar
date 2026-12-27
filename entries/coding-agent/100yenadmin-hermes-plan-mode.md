---
name: "Hermes Plan Mode"
genre: "coding-agent"
url: "https://github.com/100yenadmin/hermes-plan-mode"
repo: "100yenadmin/hermes-plan-mode"
license: "MIT"
stars: 1460
language: "Python"
created: "2026-09-23"
updated: "2026-12-25"
forks: 15
open_issues: 23
commits_30d: 17
commit_cadence: "weekly"
commits_90d: 100
size_kb: 8478
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・実行条件。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/GitTrend0x/status/2131600013708980392"]
fetched_at: "2026-12-27T14:20:03.782368+00:00"
---

# Hermes Plan Mode

## 出来ること

- Hermes Agentにプランモードを追加し、読み取り中心の調査と計画作成の後、承認を受けて同じターン内に実装へ進む。READMEによると、承認カードで自動編集許可、ファイル編集ごとの確認、計画継続を選べる。計画ファイルはMarkdownで`<cwd>/.hermes/plans`に保存され、進捗をtodoリストやカードで表示する。

## 目的・背景

- READMEでは、Hermes本体の`/plan`はモデルが無視できるプロンプトであるため、`pre_tool_call`フックで編集などのツールをブロックする仕組みを設けたと説明している。ブロック対象外としてCodex app-server runtimeとTUIの`/background`、`btw`サイドエージェントを挙げている。

## 依存関係

- READMEには追加依存関係不要と記載。APIキーも不要と記載されている。

## 実行条件

- Hermes 0.21.3以降がclassic CLIの要件。gateway、TUI、Desktopでは0.21.5（v2026.9.24）以降が必要で、0.21.6以降を推奨。インストール後は稼働中のHermesセッションを再起動し、messaging gateway利用時は`hermes gateway restart`を実行するようREADMEに記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の導入コマンドは`hermes plugins install 100yenadmin/hermes-plan-mode --enable`。プロジェクト内でHermesを起動し、`/plan <タスク>`を入力する。エージェントがコードを調査して計画を作成・提示し、承認後に実装する。状態確認は`/planmode status`、計画一覧は`/planmode list`、終了は`/planmode off`。

## 変更履歴

- 2026-12-27: 初回登録
