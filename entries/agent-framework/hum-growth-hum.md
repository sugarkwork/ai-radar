---
name: "Hum"
genre: "agent-framework"
url: "https://github.com/hum-growth/hum"
repo: "hum-growth/hum"
license: "MIT"
stars: 5
language: "Python"
created: "2026-04-05"
updated: "2026-05-12"
forks: 0
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 680
archived: false
flags: ["unverified"]
risk_notes: "投稿案の作成・公開を代理店の業務と同等に代替できることや、費用が無料になることはREADMEから確認できない。X・LinkedInのAPI接続条件や料金も、提示されたREADME範囲では不明。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/itsak1to/status/2132616692366704759"]
fetched_at: "2026-12-26T17:42:52.137477+00:00"
---

# Hum

## 出来ること

- X・LinkedIn向けの投稿案を作成するAIエージェント用スキル。READMEでは、フィードの収集と順位付け、調査に基づくアイデア出し、利用者の文体に沿った投稿案作成、承認後のAPI経由での公開、コメント返信案の作成などを説明している。

## 目的・背景

- 日々の情報収集から投稿案作成までのコンテンツ作成フローを支援する。投稿案の作成前に、調査・アウトライン・承認の段階を設けるとREADMEに記載されている。

## 依存関係

- READMEのセットアップ手順では、リポジトリ直下で bash setup.sh を実行して仮想環境を作成し、requirements.txt の依存関係をインストールする。

## 実行条件

- READMEにはClaude Code、OpenClaw/ClawHub、Codex、Gemini CLI向けの導入手順がある。Pythonコマンドの例は仮想環境を有効化した状態を前提としている。データ保存先は設定または HUM_DATA_DIR で指定でき、未設定時の既定値は ~/Documents/hum。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのCodex向け手順では agents/openai.yaml をエージェント用ディレクトリへコピーする。セットアップ後は /hum init でデータディレクトリとテンプレートを作成し、音声・対象読者・投稿先・コンテンツの柱・知識ソースを設定する。全体の定期実行にはスケジューラが必要。

## 変更履歴

- 2026-12-26: 初回登録
