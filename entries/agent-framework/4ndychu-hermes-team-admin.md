---
name: "hermes-team-admin"
genre: "agent-framework"
url: "https://github.com/4ndychu/hermes-team-admin"
repo: "4ndychu/hermes-team-admin"
stars: 5
forks: 0
open_issues: 0
size_kb: 495
language: "Python"
created: "2026-12-12"
updated: "2026-12-12"
archived: false
license: "MIT"
commits_30d: 6
commits_90d: 6
commit_cadence: "weekly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/GitTrend0x/status/2133411925295784044"]
fetched_at: "2026-12-25T09:52:55.186355+00:00"
---

# hermes-team-admin

## 出来ること

- Hermes Agentのグループチャット（ルーム）の作成、メンバー変更、名称・設定の管理、退出・解散、およびエージェントの作成、改名、画像・表示設定、削除をCLIで行う。チャット内でメインエージェントに依頼して操作するスキルも含む。READMEでは、変更前のバックアップ、変更ログ、削除時の確認動作を説明している。

## 目的・背景

- READMEによると、Hermes Agentのグループチャット管理はデスクトップアプリからしか行えず、エージェントが呼び出せるツールもなかったため、HermesのゲートウェイメソッドとHermes付属コマンドを使うCLIおよびスキルとして提供する。

## 依存関係

- README記載の要件は、ゲートウェイが稼働しているHermes Agentと、PATH上のPython 3.9以降。追加のpipインストールは不要とされ、スクリプトが必要時にHermes付属のPythonへ切り替える。

## 実行条件

- READMEの手順はmacOSの`~/.hermes/skills/hermes-team-admin`への配置を例示し、インストール後に新しいチャットを開始してスキルを読み込ませる。READMEは対象プラットフォームをmacOSと表示している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、`git clone https://github.com/4ndychu/hermes-team-admin ~/.hermes/skills/hermes-team-admin`で配置し、`python3 ~/.hermes/skills/hermes-team-admin/scripts/hermes_rooms.py doctor`を実行する。doctorは変更を行わないと説明されている。その後、新しいチャットを開始する。

## 変更履歴

- 2026-12-25: 初回登録
