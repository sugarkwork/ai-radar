---
name: "Tangentry"
genre: "rag"
url: "https://github.com/mu-zi-lee/Tangentry"
repo: "mu-zi-lee/Tangentry"
license: "MIT"
stars: 294
language: "Go"
created: "2026-10-17"
updated: "2026-12-19"
forks: 35
open_issues: 3
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 100
size_kb: 18237
archived: false
flags: ["unverified"]
risk_notes: "READMEはプロジェクトを0.xの早期段階と説明しており、インターフェースとデータ構造は変更される可能性がある。記載された機能や手順はREADME上の説明で、独立した実機検証はしていない。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/Chenfacai0/status/2124174246528405733"]
fetched_at: "2026-12-26T14:36:50.234986+00:00"
---

# Tangentry

## 出来ること

- B站、YouTube、小红书、抖音、小宇宙のポッドキャスト、RSS、ウェブ記事をまとめて扱うローカル優先の読書・ノートツール。公式READMEは、字幕の同期表示・検索・翻訳、字幕がない場合の転録、動画のフレームを添付した時間位置つきノート、本文やPDFの位置に紐づくノート、Markdown ZIP出力を機能として説明している。

## 目的・背景

- 複数サービスに散らばったコンテンツを一つの画面で購読・検索・保存し、動画やポッドキャストも字幕・文字起こしを通じて読み返せるようにすることを目的としている。これはREADMEに記された作者側の説明。

## 依存関係

- ソース実行時はGo 1.27以上、Node.js 24以上が必要とREADMEに記載。ダウンロードとフレーム取得にはyt-dlpとFFmpeg、ローカル文字起こしにはPython 3が任意で必要。READMEはwhisper.cpp、faster-whisper、Qwen3-ASRなどの文字起こし手段も列挙している。

## 実行条件

- README記載の実行方法は、macOS・Windows・Linux向けデスクトップアプリ、Docker、ソースからの起動。ソース実行例は `make server` の後に `./build/tangentry-server -data ./data -addr 127.0.0.1:7380` を実行する。Dockerではデータ用ボリュームを `/data` にマウントする例がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEの「快速开始」では、デスクトップ利用はGitHub Releasesから対象OSのパッケージを取得する手順、Docker利用は `docker compose up -d` または `docker run` の例、ソース利用はGo・Node.jsの要件を満たして `make server` を実行する手順が案内されている。

## 変更履歴

- 2026-12-26: 初回登録
