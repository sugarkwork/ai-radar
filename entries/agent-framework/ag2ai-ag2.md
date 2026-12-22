---
name: "AG2"
genre: "agent-framework"
url: "https://github.com/ag2ai/ag2"
repo: "ag2ai/ag2"
stars: 5142
forks: 850
open_issues: 169
size_kb: 625098
language: "Python"
created: "2024-11-11"
updated: "2026-12-22"
archived: false
license: "Apache-2.0"
commits_30d: 90
commits_90d: 100
commit_cadence: "daily"
flags: []
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/hsianghui/status/2135176904953172343"]
fetched_at: "2026-12-22T13:31:19.878214+00:00"
---

# AG2

## 出来ること

- READMEによると、Agentによるモデル呼び出し、Python関数のツール化、人による確認を待つ処理、Networkの型付きチャネルによる複数エージェントの連携に対応する。任意のハーネスで知識の永続化、コンテキスト構成、履歴の圧縮を扱う。

## 目的・背景

- 複数のAIエージェントが協力してタスクを解くためのPythonフレームワーク。v1.0では import ag2 を使用する。従来の autogen 名前空間と ConversableAgent、GroupChat 等は別リポジトリの AG2 Classic に移行した。READMEは直接の互換アップグレードではないと明記している。

## 依存関係

- Python 3.11以上。基本依存関係は標準インストールに含まれ、モデル提供元に応じて openai、anthropic、gemini、ollama 等の追加依存関係を選ぶ。

## 実行条件

- READMEはWindows/LinuxとMac向けのインストール例を掲載。OpenAI利用例では OPENAI_API_KEY を環境変数に設定する。Agent.ask は非同期で、応答本文は reply.body から取得する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Python 3.11以上で pip install 'ag2[openai]' を実行する。
2. OPENAI_API_KEY を環境変数に設定する。
3. 以下を Python ファイルとして実行する。
```python
import asyncio
from ag2 import Agent
from ag2.config import OpenAICompletionsConfig

agent = Agent("assistant", prompt="You are a helpful assistant.",
              config=OpenAICompletionsConfig(model="gpt-4o-mini"))

async def main():
    reply = await agent.ask("Summarize the main differences between Python lists and tuples.")
    print(reply.body)

asyncio.run(main())
```

## 変更履歴

- 2026-12-22: 初回登録
