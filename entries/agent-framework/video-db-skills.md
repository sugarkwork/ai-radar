---
name: "VideoDB Skills"
genre: "agent-framework"
url: "https://github.com/video-db/skills"
repo: "video-db/skills"
license: "MIT"
stars: 163
language: "unknown"
created: "2026-02-24"
updated: "2026-12-27"
forks: 15
open_issues: 12
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 37
size_kb: 2641
archived: false
flags: ["unverified"]
risk_notes: "投稿にあるGPT-6.3 Astraとの特別な連携・能力向上はREADMEで確認できない。README記載の機能・効果は独立検証していない。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/_made_by_joy/status/2131753438178599232"]
fetched_at: "2026-12-27T10:07:46.827660+00:00"
---

# VideoDB Skills

## 出来ること

- READMEによると、VideoDBのスキルと連携機能をAIエージェントから利用し、動画のアップロード、文字起こし・字幕・翻訳、動画内検索や質問、クリップ作成、縦横比の変更、字幕や音楽などのタイムライン編集、ライブ配信の監視などを行える。ローカルファイル、AI生成、吹き替え、サンドボックス計算、デスクトップキャプチャはPython SDKを使うコーディングエージェント側の機能として説明されている。

## 目的・背景

- VideoDBの動画処理をエージェントから自然言語で利用するためのスキル群。READMEでは `video-search`、`video-clips`、`video-subtitles`、`video-edit`、`video-live`、`videodb` の用途を案内している。

## 依存関係

- README記載のSDK手順ではPython 3.9以上と `videodb>=0.5.0` が必要。APIキーを使い、`.env` に保存する方法も案内されている。MCP接続はStreamable HTTPとOAuthに対応するクライアントを使う。

## 実行条件

- スキルの導入は `npx skills add video-db/skills`。MCP利用にはVideoDBアカウントへのログインが必要。READMEでは無料アカウントに10ドル分のクレジットが付き、カード不要と説明している。SDK利用ではAPIキーが必要。デスクトップ画面・音声キャプチャは、コーディングエージェントを実行する本人のコンピューター上で、macOSまたはWindowsに対応すると記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. 対応するコーディングエージェントで `npx skills add video-db/skills` を実行する。2. VideoDB SDKを使う場合はPython 3.9以上と `videodb>=0.5.0` を用意し、VideoDBのAPIキーを `.env` に設定する。3. 目的に応じて `video-search`、`video-clips`、`video-subtitles` などのスキルをエージェントに読み込ませる。MCP連携を使う場合は `https://mcp.videodb.io/mcp` をクライアントに設定してアカウント認証する。

## 変更履歴

- 2026-12-27: 初回登録
