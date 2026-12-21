---
name: "Langroid"
genre: "agent-framework"
url: "https://github.com/langroid/langroid"
repo: "langroid/langroid"
stars: 4159
forks: 445
open_issues: 52
size_kb: 144183
language: "Python"
created: "2023-04-16"
updated: "2026-12-20"
archived: false
license: "MIT"
commits_30d: 23
commits_90d: 100
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・依存関係。"
type: "repo"
added: "2026-12-21"
first_seen: "2026-12-21"
sources: ["https://x.com/hsianghui/status/2134597051686244639"]
fetched_at: "2026-12-21T01:12:41.895243+00:00"
---

# Langroid

## 出来ること

- 公式READMEは、LLM、ベクトルストア、ツール／関数などを任意に組み合わせたエージェントをタスクに割り当て、メッセージを交換しながら問題を解くLLMアプリケーション向けフレームワークと説明している。MCPサーバーのツールをLangroidのToolMessageに変換するアダプターも案内されている。

## 目的・背景

- READMEによると、LangroidはCMUおよびUW-Madisonの研究者によるPythonフレームワークで、Actor Frameworkに着想を得たマルチエージェント方式を採用する。READMEはLangChainなど他のLLMフレームワークを使わないと説明している。

## 依存関係

- READMEには、LLM、ベクトルストア、ツール／関数をエージェントに任意で組み合わせる構成例がある。特定の必須依存パッケージやバージョンは、このREADME抜粋からは確認できない。

## 実行条件

- READMEのコード例はPythonを使用し、OpenAI互換API経由のモデル設定例を示している。例ではOpenAI GPT-4oを指定し、OllamaのMistralも候補として記載している。Pythonのバージョンや各プロバイダーの認証条件は、このREADME抜粋からは確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、`OpenAIGPTConfig`でモデルを設定し、`ChatAgentConfig`と`ChatAgent`でエージェントを作成、`Task`でタスクを構成して`run()`を呼び出す。2エージェント例ではTeacherタスクにStudentタスクを`add_sub_task()`で追加して実行する。README掲載の手順であり、この確認では実行していない。

## 変更履歴

- 2026-12-21: 初回登録
