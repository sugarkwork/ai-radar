---
name: "易创（easy-writing）"
genre: "other"
url: "https://github.com/yilujian/easy-writing"
repo: "yilujian/easy-writing"
license: "AGPL-3.0"
stars: 1055
forks: 187
open_issues: 53
size_kb: 62129
language: "Vue"
created: "2026-08-31"
updated: "2026-12-08"
archived: false
commits_30d: 3
commits_90d: 15
commit_cadence: "monthly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・実行条件。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/ruyi3699/status/2122232200049414623"]
fetched_at: "2026-12-21T17:42:44.652548+00:00"
---

# 易创（easy-writing）

## 出来ること

- READMEでは、ローカルで使う小説執筆デスクトップソフトとして紹介されている。執筆、作品・章の管理、参考資料（大纲・角色・设定・时间线・故事线）、AIによる執筆補助やワークフロー、ランキング情報の取得機能を説明している。AI機能には自分で用意したAPIキーが必要と記載されている。

## 目的・背景

- READMEは、作品・設定・執筆記録を自分のPCに保存し、基本的な執筆機能をオフラインで使えるソフトとして説明している。デスクトップ版の作品データはSQLiteデータベースに保存されるとの説明がある。

## 依存関係

- 利用時のAI機能は、利用者が設定するモデルサービスとAPIキーを使う。OllamaやLM Studioなどのローカルモデルも利用可能とREADMEに記載されている。開発・ビルドにはpnpmが記載され、デスクトップ開発にはRustが必要。

## 実行条件

- READMEの案内では、macOSは.dmg、Windowsは.exeインストーラーをReleasesから取得する。ランキング取得機能はデスクトップ版が必要で、ブラウザモードでは利用できないと説明されている。AI機能の費用は設定したモデルサービスの利用量に応じるとの記載がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの「快速上手」より：1. アプリを起動し「新建作品」で作品を作成して執筆を始める。2. AIを使う場合は、サイドバーの「模型管理」でサービス事業者のプリセットを選び、自分のAPIキーを入力して接続テスト・保存を行い、既定モデルに設定する。3. 提示詞を変更する場合は「提示词管理」を開き、場面ごとの提示詞を編集する。

## 変更履歴

- 2026-12-22: 初回登録
