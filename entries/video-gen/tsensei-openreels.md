---
name: "OpenReels"
genre: "video-gen"
url: "https://github.com/tsensei/OpenReels"
repo: "tsensei/OpenReels"
license: "MIT"
stars: 276
language: "TypeScript"
created: "2026-03-28"
updated: "2026-04-10"
forks: 61
open_issues: 2
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 65635
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/RealMarvelX/status/2135795452389802279"]
fetched_at: "2026-12-24T18:26:13.526322+00:00"
---

# OpenReels

## 出来ること

- トピックを入力し、調査、台本、音声、映像、音楽、字幕、編集を経て縦型MP4を生成するAIパイプライン。READMEではWeb UI、REST API、Docker、CLIを案内し、LLM・検索・TTS・画像・動画・音楽・ストック素材の各プロバイダーを選択できると説明している。

## 目的・背景

- YouTube、Instagram、TikTok向けの短尺動画制作を、トピック入力から完成動画まで一つのパイプラインで行うことを目的としている。

## 依存関係

- ローカル開発の前提条件はNode.js 22以上、pnpm、ffprobe。README記載のプロバイダーを利用する場合、選んだ機能に応じて各サービスのAPIキーが必要。ローカル音声合成のKokoroはキー不要と記載されている。

## 実行条件

- READMEはDocker ComposeによるWeb UI/API/Workerの起動と、Node.js環境でのCLI実行を案内している。最低構成としてLLMプロバイダーとTTSプロバイダーを選ぶ手順があり、利用する画像・動画・音楽・ストック機能によって追加のキーが必要になる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ローカル実行の場合、リポジトリをcloneし、`pnpm install`後に`.env.example`を`.env`へコピーして必要なAPIキーを設定する。例：`pnpm start "the fall of the Roman Empire" --provider google`。キー設定なしで試す場合の手順として、`pnpm start "your topic" --dry-run`もREADMEに記載されている。

## 変更履歴

- 2026-12-24: 初回登録
