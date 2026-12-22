---
name: "AI Town"
genre: "agent-framework"
url: "https://github.com/a16z-infra/ai-town"
repo: "a16z-infra/ai-town"
license: "MIT"
stars: 10960
language: "TypeScript"
created: "2023-07-16"
updated: "2026-12-08"
forks: 1285
open_issues: 81
commits_30d: 5
commit_cadence: "weekly"
commits_90d: 13
size_kb: 18967
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・依存関係・実行条件。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/Yarad_ai/status/2134303837624189034"]
fetched_at: "2026-12-21T19:27:08.744245+00:00"
---

# AI Town

## 出来ること

- READMEでは、AIキャラクターが仮想の町で暮らし、会話し、交流するアプリを提供すると説明している。Convexをゲームエンジン、データベース、ベクトル検索に使い、PixiJSでゲーム画面の描画などを行う。

## 目的・背景

- 独自のAI Townを簡単に構築・カスタマイズするためのデプロイ可能なスターターキット。研究論文「Generative Agents: Interactive Simulacra of Human Behavior」に着想を得たとREADMEに記載されている。共有グローバル状態、トランザクション、シミュレーションエンジンを備えた拡張基盤を提供することを主な目的としている。

## 依存関係

- README記載の主な構成要素はConvex、PixiJS。ローカル推論の既定構成ではOllamaを使い、既定チャットモデルはllama3、埋め込みモデルはmxbai-embed-large。OpenAIやTogether.aiなど、OpenAI API互換のクラウドLLMも設定可能。Clerk認証は任意。

## 実行条件

- 標準構成ではConvexアカウントが必要。Docker Composeによるセルフホスト構成も案内されている。LLM接続はOllamaローカル推論またはクラウドLLMを選べる。READMEにNode.js等の具体的なバージョン条件は記載されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 標準構成のREADME手順: `git clone https://github.com/a16z-infra/ai-town.git`、`cd ai-town`、`npm install` の後、Convexアカウントにログインして `npm run dev` を実行する。Ollamaを使う場合はインストール・起動後に `ollama pull llama3`、`ollama run llama3` を実行してモデルを用意・確認する。Docker構成は `docker compose up --build -d`。これらはREADME掲載手順であり、ここでは実行検証していない。

## 変更履歴

- 2026-12-22: 初回登録
