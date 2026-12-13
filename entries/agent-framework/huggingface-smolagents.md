---
name: "smolagents"
genre: "agent-framework"
url: "https://github.com/huggingface/smolagents"
repo: "huggingface/smolagents"
license: "Apache-2.0"
stars: 30794
language: "Python"
created: "2024-12-05"
updated: "2026-12-11"
forks: 3335
open_issues: 672
commits_30d: 33
commit_cadence: "daily"
commits_90d: 38
size_kb: 7569
archived: false
flags: ["unverified"]
risk_notes: "READMEの例は動作を独立検証していない。利用するモデルや推論プロバイダーによってAPIキー等の設定が必要な例がある。"
type: "repo"
added: "2026-12-13"
first_seen: "2026-12-13"
sources: ["https://x.com/hey_SpencerAI/status/2120249184079208732"]
fetched_at: "2026-12-13T03:40:59.987255+00:00"
---

# smolagents

## 出来ること

- 公式READMEでは、少ないコードでエージェントを実行するライブラリとして説明されている。CodeAgentは行動をコードとして記述し、Blaxel、E2B、Modal、Dockerのサンドボックス環境で実行できると記載。Hub連携、各種LLM、MCPサーバー等のツール、テキスト・画像・動画・音声入力への対応も説明されている。

## 目的・背景

- READMEは、エージェントのロジックを小さく保ち、過剰な抽象化を避ける方針を掲げている。これらはプロジェクト側の説明であり、独立評価ではない。

## 依存関係

- READMEのクイックデモでは `pip install "smolagents[toolkit]"` を案内している。モデルやツールの選択によって追加の設定・依存先が異なる。

## 実行条件

- READMEにはPythonからの実行例と `smolagent`、`webagent` CLIの例がある。OS、最低Pythonバージョン、各バックエンドの必要条件は添付READMEから確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README掲載の例：`pip install "smolagents[toolkit]"` を実行し、Pythonで `from smolagents import CodeAgent, WebSearchTool, InferenceClientModel`、`model = InferenceClientModel()`、`agent = CodeAgent(tools=[WebSearchTool()], model=model, stream_outputs=True)` と定義して、`agent.run("How many seconds would it take for a leopard at full speed to run through Pont des Arts?")` を呼び出す。これはREADMEの手順例であり、この環境での動作確認はしていない。

## 変更履歴

- 2026-12-13: 初回登録
