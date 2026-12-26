---
name: "PolyWeather Pro"
genre: "finance-quant"
url: "https://github.com/yangyuan-zhen/PolyWeather"
repo: "yangyuan-zhen/PolyWeather"
license: "AGPL-3.0"
stars: 372
language: "Python"
created: "2026-02-05"
updated: "2026-11-14"
forks: 82
open_issues: 1
commits_30d: 0
commit_cadence: "stale"
commits_90d: 2
size_kb: 142674
archived: false
flags: ["unverified"]
risk_notes: "元投稿にある118種の取引戦略、自然言語による取引指示、Polymarket自動売買機能はREADMEで確認できない。このリポジトリは気温決済市場向けとして説明されている。README記載の機能や運用状況は作者の説明であり、独立した動作確認はしていない。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/Co1n99/status/2132876085755097219"]
fetched_at: "2026-12-26T09:17:29.719767+00:00"
---

# PolyWeather Pro

## 出来ること

- READMEによると、51都市の観測・予報を集約し、複数モデルの最高気温をDEBで統合する。時間別予報の合意経路、決済条件に合わせた気温確率、観測値や市場バケットとの照合をダッシュボードで扱う。Telegram botや運用状況を確認するための機能も記載されている。これらはREADME上の説明で、独立した動作確認はしていない。

## 目的・背景

- 気温決済市場に向けた気象インテリジェンス基盤として説明されている。公開リポジトリには気象データ集約、コア分析、ダッシュボード、botの基本機能などを含む一方、READMEは内部の商用リスク規則、価格戦略、取引bot実行コードなどを含まないとしている。

## 依存関係

- READMEには本リポジトリの依存パッケージ一覧が示されていない。運用状態・キャッシュ・一部の学習やバックフィル処理はSQLiteを主経路とし、本番ではRedis Stream、ローカルまたは単一ノードではSQLiteへのフォールバックが記載されている。

## 実行条件

- READMEは、予報APIの利用にentitlement token認証が必要と説明している。ローカルまたは単一ノード運用ではイベント再生にSQLiteを使い、本番ではRedis Streamを使うとの記載がある。詳細なセットアップ手順や必要な実行環境は、提示されたREADME本文では確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 提示されたREADME本文には、リポジトリのセットアップや起動手順は確認できない。READMEが案内する公開ドキュメントセンターには現行ターミナルやチャート等の説明があると記載されているが、ここではその内容を確認していない。

## 変更履歴

- 2026-12-26: 初回登録
