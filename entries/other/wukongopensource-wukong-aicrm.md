---
name: "Wukong AICRM（悟空 AICRM）"
genre: "other"
url: "https://github.com/WuKongOpenSource/Wukong-AICRM"
repo: "WuKongOpenSource/Wukong-AICRM"
license: "unknown"
stars: 2220
language: "Java"
created: "2026-02-04"
updated: "2026-10-09"
forks: 359
open_issues: 6
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 13153
archived: false
flags: ["unverified"]
risk_notes: "READMEは製品機能を説明していますが、ここでは独立した実機検証を確認していません。README記載のライセンス表示は非商用利用とし、商用利用には許可が必要としています。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/Ryrenz/status/2138547221662478780"]
fetched_at: "2026-12-31T14:19:53.013475+00:00"
---

# Wukong AICRM（悟空 AICRM）

## 出来ること

- READMEでは、顧客・連絡先・商談・フォロー記録の管理、AI対話、企業文書を使うRAG知識ベース、タスクやリマインダーの生成、チーム協業、メール連携を製品機能として紹介しています。これらはREADME上の説明であり、独立した動作確認結果ではありません。

## 目的・背景

- 販売チーム向けに、顧客情報、コミュニケーション記録、タスク、企業知識、AI対話を一つのCRMワークフローにまとめることを目的としてREADMEで説明しています。

## 依存関係

- README記載の技術スタックは、バックエンドがJava 21、Spring Boot 3.x、Spring AI、PostgreSQL、Redis、MinIO、フロントエンドがVue 3、TypeScript、Element Plus、Tailwind CSS、Pinia、Viteです。AI連携はOpenAI互換APIに対応すると記載されています。

## 実行条件

- Docker導入ではDockerとDocker Composeが前提です。ソース導入ではJDK 21以上、Node.js 18以上、Maven 3.8以上、PostgreSQL 17、Redis 6以上が必要とREADMEにあります。初回起動前にデータベース、AI API Key等の設定が必要です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのDocker手順は、`git clone https://github.com/WuKongOpenSource/Wukong-AICRM.git`、`cd Wukong-AICRM/docker`、`docker-compose up -d`です。ソース手順では、バックエンドで`mvn clean install`と`mvn spring-boot:run`、フロントエンドで`npm install`と`npm run dev`を実行します。

## 変更履歴

- 2026-12-31: 初回登録
