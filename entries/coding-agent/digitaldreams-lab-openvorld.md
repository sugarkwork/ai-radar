---
name: "OpenVorld"
genre: "coding-agent"
url: "https://github.com/DigitalDreams-Lab/OpenVorld"
repo: "DigitalDreams-Lab/OpenVorld"
license: "MIT"
stars: 41
language: "JavaScript"
created: "2026-11-15"
updated: "2026-12-11"
forks: 6
open_issues: 4
commits_30d: 27
commit_cadence: "daily"
commits_90d: 100
size_kb: 89768
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/dextune/status/2131313037319524552"]
fetched_at: "2026-12-27T18:43:24.089268+00:00"
---

# OpenVorld

## 出来ること

- プロジェクトごとにエージェントの名前・役割・作業場所を設定し、個別またはパーティーで会話できます。パーティーではメンバー間の@メンションによる引き継ぎとファイル共有に対応。作業状況をタスク表示やツール活動で確認でき、エージェントがフォルダー・コマンド・サイトへのアクセスを必要とすると承認を求めます。READMEでは、Claude CodeやCodexなどのインストール済みエージェント、OpenAI互換APIプロバイダーを接続先として挙げています。

## 目的・背景

- エージェントの作業をRPG風の世界として見える形にし、誰が何をしているかを把握しやすくするためのオープンソース・ハーネス。READMEによると、世界と履歴はローカルに保存され、OpenVorldアカウントやホスト型バックエンドはありません。接続したモデルプロバイダーやウェブサイトには、利用者が送るリクエストが渡ります。

## 依存関係

- READMEに記載された開始要件はNode.js 20以上とnpmです。ブラウザー作業にはChromeまたはEdgeが必要と記載されています。

## 実行条件

- デスクトップシェルはmacOS、Windows、Linuxに対応。README記載の起動手順は `git clone https://github.com/DigitalDreams-Lab/OpenVorld.git`、`cd OpenVorld`、`npm install`、`npm run desktop`。ブラウザーで使う場合は `npm run dev` を実行して表示されたローカルアドレスを開きます。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. READMEの手順でリポジトリを取得し、`npm install` の後に `npm run desktop` を実行します。
2. 世界を作成し、村またはオフィスとプロジェクトフォルダーを選びます。
3. メンバーごとの設定でエージェントを接続し、パーティーを作成して共有タスクを開始します。
4. 作業中に表示されるアクセス要求を確認し、生成されたファイルを開きます。

## 変更履歴

- 2026-12-27: 初回登録
