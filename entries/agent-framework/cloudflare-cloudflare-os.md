---
name: "Cloudflare OS"
genre: "agent-framework"
url: "https://github.com/cloudflare/cloudflare-os"
repo: "cloudflare/cloudflare-os"
license: "Apache-2.0"
stars: 12200
language: "TypeScript"
created: "2026-04-15"
updated: "2026-12-24"
forks: 1543
open_issues: 288
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 113728
archived: false
flags: ["unverified"]
risk_notes: "READMEはearly accessと説明し、v2は開発中でrough edgesがあるとしている。セキュリティ上の効果や実用性はREADME記載の説明であり、独立検証は未確認。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/0xGky/status/2133747074214613346"]
fetched_at: "2026-12-24T13:40:54.588314+00:00"
---

# Cloudflare OS

## 出来ること

- 公式READMEによると、会社の運用知識を事前に含めたAgentチャットUI、Agentで小規模アプリ（gadgets）を作成して共有するためのサンドボックス環境、Agentとアプリに制約を適用するGatekeepersを提供する。Gatekeepersは外部サービスへのアクセスを仲介し、認可、対象リソースへのアクセス制限、操作ログ、サイドエフェクトのある操作に対する人間の承認機会を扱うと説明されている。これらの機能・効果はREADMEに記載された作者の説明で、独立検証は未確認。

## 目的・背景

- Cloudflare社内で開発・利用しているAI生産性環境をオープンソース化し、他社が自社向けにコピー・カスタマイズすることを想定している。READMEでは、ユーザーごとにサンドボックス内でアプリの個別インスタンスを動かす設計を説明している。

## 依存関係

- ローカル起動のQuick Startではpnpmをインストールする手順が示されている。ローカル実行はwranglerとworkerd上でスタック全体を起動するとREADMEに記載。その他の依存関係はここで確認できるREADME情報からは特定できない。

## 実行条件

- READMEのQuick Startでは、pnpmをインストールして `pnpm run-local` を実行し、表示された案内に従ってアクセスする。これはローカルで製品の動作を見るための手順で、READMEはproduction useを想定していないと明記している。Cloudflareアカウントへのデプロイ手段も案内されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. pnpmをインストールする。2. リポジトリで `pnpm run-local` を実行する。3. Quick Startに記載されたローカルアクセス先を開く。READMEによるとwranglerとworkerd上で全体が起動する。

## 変更履歴

- 2026-12-24: 初回登録
