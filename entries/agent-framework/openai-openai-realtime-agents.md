---
name: "Realtime API Agents Demo"
genre: "agent-framework"
url: "https://github.com/openai/openai-realtime-agents"
repo: "openai/openai-realtime-agents"
license: "MIT"
stars: 7037
language: "TypeScript"
created: "2025-01-16"
updated: "2026-01-07"
forks: 1119
open_issues: 39
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 2432
archived: false
flags: ["unverified"]
risk_notes: "遅延、費用、性能に関する説明はREADMEの記述であり、独立した実測結果として確認したものではない。"
type: "repo"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/zodchiii/status/2132162330683453734"]
fetched_at: "2026-12-15T06:42:05.927883+00:00"
---

# Realtime API Agents Demo

## 出来ること

- OpenAI Realtime APIとOpenAI Agents SDKを使った音声エージェントのデモ。READMEでは、Realtimeエージェントが基本的な会話を担い、テキストベースのsupervisorがツール呼び出しや複雑な応答を担当する「Chat-Supervisor」と、専門エージェント間で利用者を順次引き継ぐ構成を紹介している。遅延や費用、性能に関する記述はREADME上の説明。

## 目的・背景

- READMEは、既存のテキストエージェントから段階的にRealtimeエージェントへ移行する例と、複数の専門エージェントに処理を分ける例を示すデモとして説明している。

## 依存関係

- READMEに記載された構成はNext.jsのTypeScriptアプリで、OpenAI Agents SDKとOpenAI Realtime APIを使用する。

## 実行条件

- README記載の手順は、依存関係をnpmでインストールし、OPENAI_API_KEYを環境変数または.envに設定して、開発サーバーを起動するもの。APIキーの発行条件や費用は添付READMEからは確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのSetupに従い、`npm i`を実行し、`OPENAI_API_KEY`を環境変数に設定するか`.env.sample`を`.env`にコピーして値を記入する。その後`npm run dev`でサーバーを起動し、ブラウザーでアプリを開く。READMEではScenarioドロップダウンから例を切り替えられるとしている。

## 変更履歴

- 2026-12-15: 初回登録
