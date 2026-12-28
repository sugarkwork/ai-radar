---
name: "FishAgent"
genre: "agent-framework"
url: "https://github.com/chemmhi/FishAgent"
repo: "chemmhi/FishAgent"
flags: ["unverified"]
risk_notes: "各機能と運用上の効果はREADMEに記載された作者側の説明で、独立した動作確認は未実施です。README記載の環境要件はNode.js 24.12以上25未満、npm 11.6以上12未満、Docker Compose、Google Chrome正式版です。"
stars: 800
forks: 267
open_issues: 1
size_kb: 64794
language: "TypeScript"
created: "2026-09-21"
updated: "2026-12-24"
archived: false
license: "AGPL-3.0"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/fhwofjow51260/status/2130641467597295961"]
fetched_at: "2026-12-28T13:00:12.160773+00:00"
---

# FishAgent

## 出来ること

- 公式READMEによると、閑魚の買い手との会話、商品情報、注文情報などを使うAI客服Agent、商品文案のAI最適化、Workspaceでの運営支援、複数アカウント管理、注文管理と自動納品をまとめた自ホスト型プラットフォームです。自動納品はテキスト、カードキー、画像、外部APIに対応すると説明されています。これらはREADMEに記載された機能説明で、個別の動作は未検証です。

## 目的・背景

- READMEは、閑魚店舗の買い手対応、商品公開、アカウント管理、注文履行を一つの実行環境にまとめ、重要な操作に人の確認や引き継ぎを設ける目的を説明しています。

## 依存関係

- README記載の構成はWeb運営コンソール、APIサービス、独立Worker、PostgreSQL 17、Redis 7、MinIOです。モデルプロバイダーも利用する設計ですが、特定プロバイダーや必要なAPI設定の条件はこのREADME抜粋では確認できません。

## 実行条件

- READMEの環境要件はNode.js 24.12以上25未満、npm 11.6以上12未満、Docker Compose最新版、Google Chrome正式版です。開発環境の手順として、.env.exampleから.envを用意し、CREDENTIAL_ENCRYPTION_KEYを設定して、npm run deps:ci、npm run devを実行するよう記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリのルートで.env.exampleを.envにコピーし、.envに長期保存するCREDENTIAL_ENCRYPTION_KEYを設定します。READMEは、既存の暗号化データがある場合は従来のキーを維持するよう注意しています。その後、npm run deps:ciを実行し、Dockerを起動した状態でnpm run devを実行します。

## 変更履歴

- 2026-12-28: 初回登録
