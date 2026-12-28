---
name: "UVdesk Community Helpdesk"
genre: "other"
url: "https://github.com/uvdesk/community-skeleton"
repo: "uvdesk/community-skeleton"
license: "OSL-3.0"
stars: 19800
language: "CSS"
created: "2018-11-02"
updated: "2026-10-07"
forks: 562
open_issues: 82
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 6
size_kb: 35738
archived: false
flags: ["unverified"]
risk_notes: "READMEの対応言語欄には複数言語の旗があるが、日本語対応は明記されていない。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/AKhomssi/status/2137161697504682294"]
fetched_at: "2026-12-28T00:17:18.870622+00:00"
---

# UVdesk Community Helpdesk

## 出来ること

- SymfonyとBackbone.jsを基盤とする、カスタマイズ可能なヘルプデスクシステムの構築用スケルトン。チケット管理、メール連携、保存済み返信、標準ワークフロー、サポートセンター、ナレッジベース、FAQ、APIなどがREADMEに機能として記載されている。

## 目的・背景

- 組織が顧客サポート用のヘルプデスクを構築・拡張するためのCommunity Edition。READMEでは、コア、拡張、ワークフロー自動化、メールボックス、サポートセンター等のパッケージを含むと説明されている。

## 依存関係

- README記載の基盤・要件はSymfony、Backbone.js、PHP 8.1、Composer 2以上。メール機能にはPHP IMAPとPHP Mailparseが必要。MySQL利用時は5.7.23以上。

## 実行条件

- READMEではUbuntu 16.04 LTS以上またはWindows 7以上（WAMP/XAMPP）、Apache 2またはNGINX、RAM 4GB以上、1GHz以上のプロセッサを要件としている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Composerで作成する場合は `composer create-project uvdesk/community-skeleton helpdesk-project` を実行し、その後README記載のConfiguration手順に進む。

## 変更履歴

- 2026-12-28: 初回登録
