---
name: "KVideo"
genre: "other"
url: "https://github.com/KuekHaoYang/KVideo"
repo: "KuekHaoYang/KVideo"
license: "MIT"
stars: 4355
language: "TypeScript"
created: "2025-11-16"
updated: "2026-08-16"
forks: 7448
open_issues: 14
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 3135
archived: false
flags: ["unverified"]
risk_notes: "動画ソースは同梱されず、利用者が適法に利用できるソースを自ら設定する必要がある。README抜粋にDockerの具体的な起動手順、動作要件、依存条件、ライセンス本文は含まれていないため詳細は未確認。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/bkdgiffug/status/2125996000376750541"]
fetched_at: "2026-12-31T23:17:40.035568+00:00"
---

# KVideo

## 出来ること

- Next.js製の動画集約・再生アプリ。複数の動画ソースを並行検索し、HLS（.m3u8）再生、検索・再生履歴、收藏、IPTVプレイリスト、設定同期などを提供するとREADMEに記載。Chromecast、PiP、Android TV・Apple TV向けWebViewアプリにも言及がある。動画ソース自体は同梱されない。

## 目的・背景

- READMEでは、複数ソースからの動画検索・再生をまとめるアプリとして説明。視聴履歴、收藏、設定などの機能も案内されている。

## 依存関係

- README記載の主要技術はNext.js 16、React 19、Tailwind CSS 4、TypeScript。HLS再生にはhls.jsを使用。設定同期など一部機能はUpstash Redisの環境変数設定が前提。詳細な依存一覧は抜粋で未確認。

## 実行条件

- READMEはDockerデプロイに対応すると案内している。動画ソースは同梱されず、配置者が適法に利用でき、現在のデプロイ方法でアクセスを許可されたソースを設定する必要がある。Docker起動手順、必要な環境変数や実行環境の全容は提示されたREADME抜粋では確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 提示されたREADME抜粋から再現可能な起動コマンドは確認できない。READMEはDockerデプロイ対応と記載している。

## 変更履歴

- 2027-01-01: 初回登録
