---
name: "Open Artifact"
genre: "coding-agent"
url: "https://github.com/JimLiu/open-artifact"
repo: "JimLiu/open-artifact"
license: "Apache-2.0"
stars: 859
language: "TypeScript"
created: "2026-11-17"
updated: "2026-12-01"
forks: 85
open_issues: 1
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 35261
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/AIExplorerTim/status/2120366417157697769"]
fetched_at: "2026-12-01T09:48:47.266550+00:00"
---

# Open Artifact

## 出来ること

- コーディングエージェントにスライド、UIデザイン、デザインシステム、ホワイトボード、表計算、ダッシュボード、文書、短いアニメーションなどを作らせ、ローカルのエディターで編集・コメント・エクスポートできます。ページから送ったコメントをエージェントのセッションに返す機能も説明されています。対応する成果物の種類や形式はREADME記載の一覧を参照してください。

## 目的・背景

- READMEによると、旧 baoyu-design の成果物ごとのスキル構成を、エージェントに依存しない形式として再構築したプロジェクトです。ローカルデーモン、ページフレーム、共通スキル、エージェントアプリ向けプラグインで構成すると説明されています。

## 依存関係

- プラグインとして使う手順では Node.js 22.18 以降が必要です。モデルを使うページやエディターは、利用者が選んで許可したAPIキーまたはローカルのエージェントアプリを使うとREADMEに記載されています。

## 実行条件

- READMEでは、処理は利用者のマシン上で動作し、アカウントやアップロード、特定のモデル・ベンダーを必要としないと説明されています。MCPコネクターのツールをページから使う場合は、個別に許可する条件があります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Node.js 22.18 以降を用意し、GitHub ReleaseのAssetsから open-artifact-plugins.zip を取得して展開します。READMEのエージェントアプリ別手順に従って、展開したプラグインをマーケットプレイスに追加するか、指定フォルダーに配置してインストールします。Codexの場合は、展開したルートを `codex plugin marketplace add` で追加し、Pluginsから Open Artifact をインストールします。

## 変更履歴

- 2026-12-04: 初回登録
