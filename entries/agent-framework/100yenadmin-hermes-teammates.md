---
name: "Hermes Teammates"
genre: "agent-framework"
url: "https://github.com/100yenadmin/hermes-teammates"
flags: ["unverified"]
risk_notes: "READMEによると2026年12月25日にメンテナンスを終了し、最終版は1.8.0。Hermes 0.21.4〜1.2向けで、Hermes 1.3以降ではteammate呼び出しが停止後も待ち続ける場合があると記載されている。実用性や再現性は独立確認していない。"
repo: "100yenadmin/hermes-teammates"
stars: 217
forks: 4
open_issues: 1
size_kb: 7611
language: "Python"
created: "2026-10-05"
updated: "2026-12-25"
archived: false
license: "MIT"
commits_30d: 1
commits_90d: 100
commit_cadence: "monthly"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/GitTrend0x/status/2131600013708980392"]
fetched_at: "2026-12-27T14:20:18.224321+00:00"
---

# Hermes Teammates

## 出来ること

- Hermes Agentに名前・役割・指示・ツールセットを設定したteammateのロスターを追加する。READMEでは、teammateへの割り当て、実行中の確認・誘導・停止、実行結果の記録、以前の結果を引き継いだフォローアップ、KanbanカードをReviewへ送る流れを説明している。

## 目的・背景

- 同じ専門役を繰り返し使い、設定した指示やツール範囲を保ったまま作業を分担し、結果をレビューできるようにするHermes Agent用プラグイン。記載内容は公式READMEによる説明で、独立した動作検証ではない。

## 依存関係

- Hermes Agent 0.21.4〜1.2が必要。READMEによるとプラグインはインプロセス実行が必要で、これはデフォルト設定。追加パッケージや追加APIキーは不要とされ、teammateは親エージェントのプロバイダーと認証情報を使う。Kanban連携を使う場合はHermesのkanbanツールセットを有効にする。

## 実行条件

- インストール後、プロフィールのconfig.yamlにロスターを設定してゲートウェイまたはCLIセッションを再起動し、新しいチャットを開始する。READMEではHermes 1.3以降で停止操作後もteammate呼び出しが待ち続ける場合があると注意している。メンテナンスは2026年12月25日に終了し、README記載の最終リリースは1.8.0。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順: `hermes plugins install 100yenadmin/hermes-teammates --enable` でインストールする。プロフィールのconfig.yamlでロスターを設定し、Kanbanを使う場合は `hermes tools enable kanban` を実行する。再起動して新しいチャットを開始し、teammateに分担させたいタスクを送る。

## 変更履歴

- 2026-12-27: 初回登録
