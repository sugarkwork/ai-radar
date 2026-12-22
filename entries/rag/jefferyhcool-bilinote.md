---
name: "BiliNote"
genre: "rag"
url: "https://github.com/JefferyHcool/BiliNote"
repo: "JefferyHcool/BiliNote"
stars: 7970
forks: 1005
open_issues: 188
size_kb: 64457
language: "Python"
created: "2025-04-13"
updated: "2026-12-18"
archived: false
license: "MIT"
commits_30d: 8
commits_90d: 12
commit_cadence: "weekly"
flags: []
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/lwssfxhj/status/2134893630045446362"]
fetched_at: "2026-12-21T08:15:35.471999+00:00"
---

# BiliNote

## 出来ること

- READMEによると、Bilibili、YouTube、抖音、快手の動画やローカル動画からMarkdown形式のノートを生成する。スクリーンショット、元動画へのリンク、履歴管理、RAGとFunction Callingを使ったノートへの質問応答を備える。

## 目的・背景

- 動画の内容を整理し、要点の閲覧や元動画への参照を容易にするためのツール。投稿では他者の動画分析への利用を紹介している。開幕や編集テンポの分析精度についてはREADMEに具体的な評価がない。

## 依存関係

- バックエンドはFastAPI、フロントエンドはReactとVite。ソース実行にはFFmpegが必要。LLMはOpenAI、DeepSeek、Qwen等を設定できる。音声転写にはFast-Whisper、MLX-Whisper、Groq、BCutを挙げている。Docker版にはFFmpegが含まれる。

## 実行条件

- Windows・macOS向けデスクトップ版、Docker版、ソース配備方法が記載されている。Windowsでは中国語を含まないパスが必要。MLX-WhisperはApple Silicon限定。GPU用Docker構成にはNVIDIA GPUとNVIDIA Container Toolkitが必要。LLM APIキーはモデル提供者設定画面から入力する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Dockerを用意し、`docker pull ghcr.io/jefferyhcool/bilinote:latest` を実行する。READMEの例では `docker run -d -p 80:80 -v bilinote-data:/app/backend/data -v bilinote-config:/app/backend/config -v bilinote-static:/app/backend/static -v bilinote-models:/app/backend/models --name bilinote ghcr.io/jefferyhcool/bilinote:latest` で起動する。画面でモデル提供者を設定し、動画を入力してノートを生成する。

## 変更履歴

- 2026-12-22: 初回登録
