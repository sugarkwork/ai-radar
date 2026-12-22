---
name: "AutoGen"
genre: "agent-framework"
url: "https://github.com/microsoft/autogen"
repo: "microsoft/autogen"
license: "CC-BY-4.0"
stars: 62047
language: "Python"
created: "2023-08-18"
updated: "2026-11-12"
forks: 9483
open_issues: 1168
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 3
size_kb: 148819
archived: true
flags: ["unverified"]
risk_notes: "公式READMEは本リポジトリがアーカイブ済みで保守終了と明記し、バグ・セキュリティ修正やサポートがなく、本番利用を推奨しないとしている。README内の利用例はPython 3.10以降とOpenAI APIアカウント・APIキーを前提とする。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/RealMarvelX/status/2122628693847634010"]
fetched_at: "2026-12-22T21:11:21.955230+00:00"
---

# AutoGen

## 出来ること

- 公式READMEはAutoGenを、自律的に動作したり人と協働したりするマルチエージェントAIアプリケーションを作るためのフレームワークと説明している。AgentToolを使い、数学・化学の専門エージェントをツールとして一般エージェントから利用する例を掲載。Playwright MCPサーバーを使うWeb閲覧エージェントの例もある。

## 目的・背景

- Microsoft Researchで始まった実験的なマルチエージェント・オーケストレーションのフレームワーク。公式READMEによれば、リポジトリはアーカイブされ、保守されていない。新規利用者にはMicrosoft Agent Frameworkを案内している。

## 依存関係

- READMEのQuickstartは `autogen-agentchat` と `autogen-ext[openai]` をインストールし、OpenAI API用の `OPENAI_API_KEY` を設定する。MCP例ではPlaywright MCPのインストールに `npm` を使う。

## 実行条件

- READMEはPython 3.10以降を要求する。掲載されたQuickstart例はOpenAI APIアカウントとAPIキーを必要とする。AutoGen Studioは試作・実演向けで、本番向けアプリではないとREADMEが注意している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の基本手順は、`pip install -U "autogen-agentchat" "autogen-ext[openai]"` を実行し、OpenAI APIキーを `OPENAI_API_KEY` に設定してから、READMEのHello World例のように `OpenAIChatCompletionClient` と `AssistantAgent` を作成して `agent.run(...)` を呼ぶこと。複数エージェント例では専門エージェントを `AgentTool` にし、一般エージェントの `tools` に渡す。これらはREADME掲載手順であり、ここでの独立実行確認を示すものではない。

## 変更履歴

- 2026-12-22: 初回登録
