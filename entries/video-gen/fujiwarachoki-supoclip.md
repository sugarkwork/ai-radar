---
name: "SupoClip"
genre: "video-gen"
url: "https://github.com/FujiwaraChoki/supoclip"
flags: ["unverified"]
risk_notes: "READMEによると非商用ソースライセンス v1.1。企業・チーム・受託制作・有料ホスティング等には事前の書面許可が必要。個人クリエイターの自己利用には収益化を含む例外がある。LICENSE本文は今回未取得。 GitHub APIでライセンスを確認できていません。"
repo: "FujiwaraChoki/supoclip"
stars: 4597
forks: 1086
open_issues: 179
size_kb: 835712
language: "Python"
created: "2025-07-28"
updated: "2026-12-23"
archived: false
license: "unknown"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/pifagor_dao/status/2122816690496946628"]
fetched_at: "2026-12-23T08:00:13.530229+00:00"
---

# SupoClip

## 出来ること

- 長尺動画からLLMで3〜7区間を選び、縦型9:16クリップに加工するとREADMEは説明する。顔中心のクロップ、単語単位の字幕、見出し、任意のB-roll、編集・書き出し機能を備える。

## 目的・背景

- 長尺のトークやポッドキャストを短い動画に再利用するためのツール。作者はOpusClipの代替として、セルフホストや透かしなしの出力を挙げている。独立した品質比較は未確認。

## 依存関係

- Docker、文字起こし用AssemblyAI APIキー、LLMプロバイダーが必要。READMEにはGoogle、OpenAI、Anthropic、ローカルOllamaの選択肢がある。完全ローカル構成は別のチュートリアルを参照するよう案内されている。

## 実行条件

- Docker Composeでセルフホスト可能。既存環境のポート設定に注意。テンプレートはFRONTEND_PORT=3107、未設定の既存環境は3001と記載。OS別要件はREADMEでは不明。利用条件はSupoClip Noncommercial Source License v1.1の説明を参照。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. git clone https://github.com/FujiwaraChoki/supoclip.git を実行し、cd supoclip で移動する。
2. ルートの .env に ASSEMBLY_AI_API_KEY、LLM=google-gla:gemini-3-flash-preview、GOOGLE_API_KEY を設定する。
3. docker-compose up -d で起動し、docker-compose logs -f で状態を確認する。
4. 起動後にWeb画面を開き、アカウントを作成して動画を投入する。取得済みREADMEでは画面URLが省略されている。

## 変更履歴

- 2026-12-23: 初回登録
