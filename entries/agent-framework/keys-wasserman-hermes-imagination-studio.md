---
name: "Imagination Studio for Hermes"
genre: "agent-framework"
url: "https://github.com/Keys-Wasserman/hermes-imagination-studio"
flags: ["unverified"]
risk_notes: "生成物の商用利用条件は各エンジンのライセンスに依存する。利用前にstudio_statusと各ライセンスを確認すること。"
repo: "Keys-Wasserman/hermes-imagination-studio"
stars: 58
forks: 6
open_issues: 0
size_kb: 16760
language: "Python"
created: "2026-11-11"
updated: "2026-11-11"
archived: false
license: "Apache-2.0"
commits_30d: 0
commits_90d: 9
commit_cadence: "monthly"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/GitTrend0x/status/2122902662765060205"]
fetched_at: "2026-12-23T13:12:18.200205+00:00"
---

# Imagination Studio for Hermes

## 出来ること

- Hermesから画像、音声付き動画、読み上げ音声、楽曲、効果音の生成を依頼できる。ジョブの確認・キャンセル、生成済みファイルの検索・取得にも対応する。

## 目的・背景

- HermesとローカルのImagination Studioを接続し、チャットから生成を依頼して成果物を受け取るためのプラグイン。長時間の生成はジョブIDを使って後から取得できる。

## 依存関係

- Hermesと別途セットアップしたImagination Studioが必要。生成モデルはStudio側で使用する。

## 実行条件

- Studioの対応環境としてDGX Spark、RTX PC、Windows on ARM、Apple Silicon Macが記載されている。別マシンのStudioには接続先URLとアクセスキーを設定する。公開インターネット上の接続先にはHTTPSが必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Imagination Studioを導入し起動する。
2. `hermes plugins install Keys-Wasserman/hermes-imagination-studio --enable` を実行する。
3. Hermesに「屋根を打つ雨の音を6秒生成して」と依頼する。

## 変更履歴

- 2026-12-23: 初回登録
