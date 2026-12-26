---
name: "Deterministic Voice IVR"
genre: "agent-framework"
url: "https://github.com/nayeemrahman13/voice-ivr"
flags: ["unverified"]
risk_notes: "READMEにライセンスの記載がなく、利用条件は不明。対応する自然言語もREADMEからは確認できない。 GitHub APIでライセンスを確認できていません。"
repo: "nayeemrahman13/voice-ivr"
stars: 1
forks: 0
open_issues: 0
size_kb: 497
language: "Python"
created: "2026-11-10"
updated: "2026-11-20"
archived: false
license: "unknown"
commits_30d: 0
commits_90d: 13
commit_cadence: "monthly"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/GitTrend0x/status/2123770926877552734"]
fetched_at: "2026-12-26T02:29:57.871157+00:00"
---

# Deterministic Voice IVR

## 出来ること

- READMEによると、TypeSafe Jevで電話メニューの意図分類や選択肢抽出を行い、承認済みの固定スクリプトをTTSで再生する構成を提供する。自由形式の分岐は`handoff_llm`で下流のLLMへ渡せる。Pythonパッケージと`jev-ivr` CLI、IVR編集・試行用のWeb Studioが含まれる。これらはREADMEに記載された機能で、独立検証は未実施。

## 目的・背景

- READMEは、Pipecatパイプラインで固定スクリプト中心の音声IVRを構築し、自由形式の応答が必要な分岐だけ下流LLMへ渡す用途を説明している。

## 依存関係

- README記載の例ではPipecat `>=1.16`、DeepgramのSTT/TTS、TypeSafe Jev APIを利用する。StudioはNext.jsとして説明され、実行手順は`npm install`。Pythonパッケージの手順は`uv sync --extra dev`。各依存の詳細なバージョンや全依存一覧はREADMEに示されていない。

## 実行条件

- READMEのPython CLI例では`TYPESAFE_API_KEY`を設定してJev評価を実行する。Pipecat例ではDeepgramのAPIキーも使用する。Studioは`.env.example`を`.env.local`へコピーして`npm run dev`で起動する手順。APIキーの料金・利用条件や自然言語対応範囲はREADMEに記載されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Pythonパッケージのディレクトリで`uv sync --extra dev`を実行し、`uv run jev-ivr schema`でスキーマを表示、`uv run jev-ivr validate path/to/menu.json --json`でメニューを検証する。Jev評価は`TYPESAFE_API_KEY=... uv run jev-ivr eval path/to/menu.json --split tune --json`の形式。Studioはリポジトリ直下で`npm install`、`cp .env.example .env.local`、`npm run dev`の順に起動する。

## 変更履歴

- 2026-12-26: 初回登録
