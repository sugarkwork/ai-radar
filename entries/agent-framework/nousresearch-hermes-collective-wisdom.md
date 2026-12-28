---
name: "Hermes Collective Wisdom"
genre: "agent-framework"
url: "https://github.com/NousResearch/hermes-collective-wisdom"
repo: "NousResearch/hermes-collective-wisdom"
license: "MIT"
stars: 27
language: "Python"
created: "2026-09-11"
updated: "2026-12-24"
forks: 14
open_issues: 23
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 3028
archived: false
flags: ["unverified"]
risk_notes: "Hermesホストの対応機能や権限付与状況によって、提案表示やTeam skillsカタログの利用可否が異なります。READMEに記載された機能・手順の独立した実機検証は未確認です。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/GitTrend0x/status/2137398217482306000"]
fetched_at: "2026-12-28T05:52:47.082492+00:00"
---

# Hermes Collective Wisdom

## 出来ること

- Hermes Agentのスキルをチームのライブラリで共有し、メンバーがNous PortalまたはHermesから特定バージョンを導入できます。共有時は公開するファイル一式をレビューし、明示的なShare操作が必要です。導入時もバージョンを確認し、宣言されたセットアップコマンドは別途承認されるまで実行されません。

## 目的・背景

- 個人が使っているHermesスキルをチームで共有するための公式プラグインです。Hermesが作成・頻用スキルの共有を提案する機能もありますが、提案には対応するホスト機能と権限が必要です。

## 依存関係

- README記載の基準はHermes Agent 0.21.5以降です。チーム機能には有効なチームへのNousアカウントが必要です。プラグイン導入ではPython依存関係が準備されます。

## 実行条件

- スキルの管理インストールはLinuxまたはmacOSに対応し、Windowsは非対応です。提案機能、ネイティブSlack/Telegramカード、Team skillsカタログはホストの対応API・権限・分離設定によって利用可否が異なります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 対応するHermesホストの端末で `hermes plugins install NousResearch/hermes-collective-wisdom --enable` を実行し、新しいHermesセッションを開始します。Gateway利用時は `hermes gateway restart` も実行します。導入状態は `hermes wisdom status`、共有スキル一覧は `hermes wisdom browse` で確認できます。

## 変更履歴

- 2026-12-28: 初回登録
