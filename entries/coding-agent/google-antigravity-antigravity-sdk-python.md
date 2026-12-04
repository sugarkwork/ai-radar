---
name: "Google Antigravity SDK"
genre: "coding-agent"
url: "https://github.com/google-antigravity/antigravity-sdk-python"
repo: "google-antigravity/antigravity-sdk-python"
license: "Apache-2.0"
stars: 4367
language: "Python"
created: "2026-04-29"
updated: "2026-11-19"
forks: 1681
open_issues: 39
commits_30d: 34
commit_cadence: "daily"
commits_90d: 100
size_kb: 2551
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/omnisc1entt/status/2128276974661468606"]
fetched_at: "2026-12-03T01:15:47.696922+00:00"
---

# Google Antigravity SDK

## 出来ること

- AntigravityとGeminiを使うAIエージェントを構築するためのPython SDK。会話と応答ストリーミング、画像・動画・音声・文書の入力、Python関数を使ったカスタムツール、MCPサーバー連携などをREADMEで紹介している。これらはREADMEに記載された機能で、独立した動作確認はしていない。

## 目的・背景

- READMEでは、エージェントの実行ループを抽象化するインフラ層として説明し、利用者がエージェントの動作に集中できることを目的としている。

## 依存関係

- 実行にはプラットフォーム別wheelに含まれるコンパイル済みランタイムバイナリが必要。READMEはリポジトリをcloneするだけでは実行できず、PyPIからインストールするよう案内している。

## 実行条件

- READMEの導入手順は `pip install google-antigravity`。Gemini API利用例では `GEMINI_API_KEY` を設定する。Gemini Enterprise Agent Platform利用時はAPIキーを使うExpress Mode、またはプロジェクト・ロケーションとApplication Default Credentials（ADC）を使うStandard Modeが記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- PyPIから `google-antigravity` をインストールし、`GEMINI_API_KEY` を設定して `python ./examples/getting_started/hello_world.py` を実行する手順がREADMEにある。

## 変更履歴

- 2026-12-04: 初回登録
