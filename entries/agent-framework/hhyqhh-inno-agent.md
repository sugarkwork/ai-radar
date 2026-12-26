---
name: "Inno Agent"
genre: "agent-framework"
url: "https://github.com/hhyqhh/inno-agent"
repo: "hhyqhh/inno-agent"
license: "MIT"
stars: 1820
language: "TypeScript"
created: "2026-05-28"
updated: "2026-12-17"
forks: 285
open_issues: 12
commits_30d: 59
commit_cadence: "daily"
commits_90d: 100
size_kb: 66884
archived: false
flags: ["unverified"]
risk_notes: "READMEでは個人利用向けとされ、複数ユーザーの同時利用や水平スケーリングには対応しないと説明されている。日本語UIは記載されておらず、UI言語として明記されているのは中国語・英語。利用にはプロバイダーのAPIキー設定が必要。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/hsianghui/status/2132819270480634191"]
fetched_at: "2026-12-26T08:53:50.569782+00:00"
---

# Inno Agent

## 出来ること

- READMEの説明では、学習者プロフィール（L1）、ネイティブWiki知識ベース（L2）、会話記録の検索（L3）を使う個人向け学習エージェント。自然言語で作成できるcronジョブ、FeishuおよびWeChat連携、ワークスペース単位のブラウザー端末を備える。デスクトップアプリ、Web UI、ターミナルCLIの3形態が案内されている。

## 目的・背景

- 一般的なコーディングエージェントを、個別説明、誤解の診断、練習問題の生成、フィードバック、復習スケジュールを支援する個人学習向けに構成したプロジェクト。READMEは、学習者モデルを閲覧・編集可能にし、学習に関する永続情報をツール経由で記録する設計方針を説明している。

## 依存関係

- Pi coding-agent SDKを基盤として使用。READMEのソース導入手順ではnpm installでSDKを取得し、プロバイダー設定にAPIキーを登録する。

## 実行条件

- README記載のNode.js要件は22.19.0以上。ソース導入例はnpm install、npm run build後に設定ファイルを用意し、npm run serverで起動する。Docker Composeでの起動方法も掲載。デスクトップアプリはmacOS（Apple Silicon）とWindows（x64）の配布案内がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ソースから使う場合、公式リポジトリをcloneしてnpm install、npm run buildを実行。runtime/config/config.jsonを用意してproviders[*].apiKeyを設定し、npm run server -- --home ./runtime --workspace ./workspace --port 3000で起動する。

## 変更履歴

- 2026-12-26: 初回登録
