---
name: "FxEmbed（FxTwitter、FixupX、FxBluesky）"
genre: "other"
url: "https://github.com/FxEmbed/FxEmbed"
repo: "FxEmbed/FxEmbed"
license: "MIT"
stars: 6825
language: "TypeScript"
created: "2022-07-13"
updated: "2027-01-01"
forks: 388
open_issues: 113
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 24087
archived: false
flags: ["unverified"]
risk_notes: "投稿にあるAIでの公開投稿・長文・プロフィール・反応の取得、およびRSS購読の機能は、添付された公式READMEでは確認できません。投稿の自動監視・情報収集の手順や効果も未確認です。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/lwssfxhj/status/2138626808387924052"]
fetched_at: "2027-01-01T20:05:05.626503+00:00"
---

# FxEmbed（FxTwitter、FixupX、FxBluesky）

## 出来ること

- FxEmbedは、Twitter/XおよびBlueskyの投稿リンクを埋め込み表示向けに扱うプロジェクトです。公式READMEは、Discord・Telegramなどで動画、投票、引用、翻訳等を埋め込む用途を説明しています。

## 目的・背景

- 投稿リンクを対応サービス向けに変換し、チャットサービス等で投稿内容を埋め込み表示するためのプロジェクトです。AIを使った投稿分析・監視やRSS購読については、添付READMEからは確認できません。

## 依存関係

- READMEのDocker手順では、Cloudflare Workerのローカル実行環境をWranglerで動かします。DockerイメージはWranglerのworkerdバイナリとの互換性を理由にnode:24-bookworm-slimを使用すると説明されています。

## 実行条件

- README記載のDocker利用ではDocker Composeを使い、設定に応じて.env.example、wrangler.example.toml、branding.example.jsonを複製・編集します。環境変数の変更後はイメージを再ビルドする手順が記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のDocker手順は、必要に応じて設定ファイルを複製・編集し、`docker compose up -d --build`で起動するものです。終了時は`docker compose down`を実行します。

## 変更履歴

- 2027-01-01: 初回登録
