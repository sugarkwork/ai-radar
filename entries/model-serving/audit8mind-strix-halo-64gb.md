---
name: "Strix Halo 64 GB"
genre: "model-serving"
url: "https://github.com/audit8mind/strix-halo-64gb"
flags: ["unverified"]
risk_notes: "掲載された測定値はREADMEに記載された実験結果であり、独立した再測定ではない。個別プロファイルの詳細な依存関係や実行条件はリンク先資料ごとに異なり、添付READMEだけでは全体を確定できない。"
repo: "audit8mind/strix-halo-64gb"
stars: 10
forks: 0
open_issues: 0
size_kb: 366
language: "Python"
created: "2026-12-19"
updated: "2026-12-29"
archived: false
license: "MIT"
commits_30d: 10
commits_90d: 10
commit_cadence: "weekly"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/ai_hakase_/status/2138608309615644911"]
fetched_at: "2026-12-31T16:24:36.912643+00:00"
---

# Strix Halo 64 GB

## 出来ること

- Ryzen AI Max+ 395とRadeon 8060Sを使った64 GB統合メモリ環境で、複数の推論エンジンやモデル構成の長文コンテキスト、同時リクエスト、メモリ圧迫、セッション再利用などを調査した記録を参照できる。READMEには構成別の観測値、ベンチマーク条件へのリンク、検証結果と限界がまとめられている。

## 目的・背景

- 64 GB統合メモリのローカルLLM推論で、長いコンテキストや複数クライアントを扱った場合の挙動を調べる独立実験プロジェクト。

## 依存関係

- 実験ごとにCrucible、Gufo、llama.cpp Vulkanなど異なるエンジンや構成を扱う。全体で共通の依存関係一覧は添付READMEに記載されていない。

## 実行条件

- READMEが示す実験ホストはRyzen AI Max+ 395、Radeon 8060S、64 GB統合メモリ。各プロファイルの詳しいセットアップ条件はREADME内の個別資料を参照。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリのREADMEからHost setupを確認し、掲載されたプロファイルのうち使用する構成の手順へ進む。READMEは一度に一つの公開プロファイルを起動するよう案内している。

## 変更履歴

- 2026-12-31: 初回登録
