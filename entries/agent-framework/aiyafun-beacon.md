---
name: "Beacon（烽火台）"
genre: "agent-framework"
url: "https://github.com/AiyaFun/beacon"
repo: "AiyaFun/beacon"
license: "AGPL-3.0"
stars: 101
language: "TypeScript"
created: "2026-08-06"
updated: "2026-12-13"
forks: 30
open_issues: 2
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 2
size_kb: 266629
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 実行条件。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/Manorgw/status/2136662033181647229"]
fetched_at: "2026-12-26T14:11:59.385173+00:00"
---

# Beacon（烽火台）

## 出来ること

- READMEでは、微博・抖音・B站・知乎・百度・YouTubeなどのトレンド集約、競合アカウントの監視、AIによる企画提案、AI原稿作成とプラットフォーム別改稿、敏感語チェック、データダッシュボード、ワークフロー、MCPサーバーを説明しています。公众号の競合監視には外部データ源またはファイル取込が必要とし、動画号は公開プロフィールと公式APIがなくデータ経路がないと記載。抖音・小红书・B站・视频号の投稿補助は管理画面の入力までで、公開操作は利用者が行う仕様とされています。これらはREADMEの説明であり、独立した動作検証ではありません。

## 目的・背景

- 継続的にコンテンツを発信するクリエイターやチーム向けに、企画選定から制作、コンプライアンス確認、投稿補助、振り返りまでを扱うSaaSとして紹介されています。

## 依存関係

- READMEの技術スタックにはNext.js 15、React 19、TypeScript、Prisma、SQLite（開発）またはPostgreSQLとpgvector（本番）、BullMQとRedis（本番）が記載されています。整機版はNode.jsを確認し、依存関係をインストールすると説明されています。任意のOpenAI互換エンドポイントを利用するとREADMEにあります。

## 実行条件

- 整機版のREADME手順は、リポジトリをcloneし、macOS/Linuxでは`bash deploy/appliance/install.sh`、WindowsではPowerShellから`deploy\appliance\install.ps1`を実行するものです。READMEはNode.jsの確認、設定生成、依存関係の導入、DB作成、ビルド等をインストールスクリプトが行うと説明しています。デスクトップ版はREADME記載の配布欄ではmacOS Apple SiliconとWindows x64が対象です。README冒頭ではオンライン版も案内されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 整機版はREADME記載の手順で`git clone https://github.com/AiyaFun/beacon.git`、`cd beacon`、`bash deploy/appliance/install.sh`（macOS/Linux）を実行します。WindowsではREADME記載のPowerShellインストールスクリプトを使います。READMEには開発用の手順として`npm install`、`.env.example`から`.env`を作成、`npm run setup`、`npm run dev`も掲載されています。

## 変更履歴

- 2026-12-26: 初回登録
