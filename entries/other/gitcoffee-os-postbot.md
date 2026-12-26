---
name: "PostBot 内容同步助手"
genre: "other"
url: "https://github.com/gitcoffee-os/postbot"
flags: ["unverified"]
risk_notes: "READMEは現行mainを快速迭代中の日常開発版と説明し、ローカル開発には安定版v1.1.20を案内している。ライセンスはApache-2.0を基礎に追加制限があると記載されているため、利用条件の詳細はLICENSEで確認が必要。投稿にある各プラットフォームでの実際の公開可否や成功率は独立確認していない。"
repo: "gitcoffee-os/postbot"
stars: 1899
forks: 265
open_issues: 7
size_kb: 1010
language: "TypeScript"
created: "2025-05-30"
updated: "2026-12-06"
archived: false
license: "Apache-2.0"
commits_30d: 2
commits_90d: 7
commit_cadence: "monthly"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/Chenfacai0/status/2136566149588677085"]
fetched_at: "2026-12-26T11:40:28.282595+00:00"
---

# PostBot 内容同步助手

## 出来ること

- READMEによると、記事・ノート・動態・画像・動画・音声を、微信、微博、今日頭条、小紅書、知乎、百家号、企鹅号、视频号、抖音、快手、哔哩哔哩などへ一度の編集で同期公開できる。ブラウザーのローカルログイン状態を利用する方式と説明されている。

## 目的・背景

- 複数の媒体アカウントへ同じ内容を繰り返し投稿する作業をまとめるための、オープンソースのマルチプラットフォーム同期配信ツール。READMEはコミュニティ版を無料とし、既定の同期公開ではAI APIキーやトークンを必要としないと説明している。

## 依存関係

- READMEには、既定の同期公開エンジンはAI APIトークンを消費しないとある。Playwright、PageAgent、OpenClaw、Hermes Agent、DeepSeek Harnessなどの自動化エンジンとの統合にも対応すると記載されているが、個別エンジンの導入条件はこのREADMEでは確認できない。

## 実行条件

- READMEはブラウザー拡張を標準提供とし、デスクトップやモバイルへの拡張も可能と説明している。OS、ブラウザーの対応版、実行時依存関係の詳細はこのREADMEに記載されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEからは、ブラウザー拡張を使い、対象媒体へログインした状態でコンテンツを一度編集して複数媒体へ同期公開する流れが読み取れる。具体的な導入・操作手順はREADMEから確認できないため、公式ユーザーガイドとクイックスタートを参照する。

## 変更履歴

- 2026-12-26: 初回登録
