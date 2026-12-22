---
name: "Editroom"
genre: "video-gen"
url: "https://github.com/robbietilton/Editroom"
repo: "robbietilton/Editroom"
stars: 3224
forks: 413
open_issues: 8
size_kb: 20543
language: "Swift"
created: "2026-11-16"
updated: "2026-12-21"
archived: false
license: "MIT"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 本文に記載した事項。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/okapi_fukugyo/status/2134442597364228376"]
fetched_at: "2026-12-21T13:51:36.864711+00:00"
---

# Editroom

## 出来ること

- READMEによると、色補正、速度変更、音声編集、字幕用テキスト配置、縦横比を変えた書き出しが可能。MagicではClaude、ChatGPT/Codex、Macのローカルモデルを選び、自然言語で編集を依頼できる。

## 目的・背景

- Mac上で動画編集を行い、AIエージェントから開いているプロジェクトの編集も依頼できるアプリ。READMEは4Kのリアルタイム再生を掲げているが、性能の実測値は未確認。

## 依存関係

- ローカルのMagicにはApple Intelligenceが必要。ClaudeとChatGPTの連携には対応アプリへのサインインが必要。macOSで開けない形式の読み込みには同梱FFmpegを使用する。更新にはSparkleを使用する。

## 実行条件

- Apple silicon搭載MacとmacOS 14以降。MagicのLocalはmacOS 26以降が必要。ソースからのビルドにはXcode 26以降が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. GitHub Releasesから最新版のDMGを取得する。
2. DMGを開き、EditroomをApplicationsへ移動する。
3. AI連携を使う場合はSettings › Magicで接続する。

## 変更履歴

- 2026-12-22: 初回登録
