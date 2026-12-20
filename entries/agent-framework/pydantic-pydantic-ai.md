---
name: "Pydantic AI"
genre: "agent-framework"
url: "https://github.com/pydantic/pydantic-ai"
repo: "pydantic/pydantic-ai"
stars: 21824
forks: 3520
open_issues: 2931
size_kb: 577738
language: "Python"
created: "2024-06-21"
updated: "2026-12-20"
archived: false
license: "MIT"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
flags: []
type: "repo"
added: "2026-12-20"
first_seen: "2026-12-20"
risk_notes: ""
sources: ["https://x.com/AKhomssi/status/2134666382726033800"]
fetched_at: "2026-12-20T21:31:00.697770+00:00"
---

# Pydantic AI

## 出来ること

- Pythonでエージェントを定義し、ツールの引数検証や型付き構造化出力を利用できる。READMEにはコーディングエージェントと感情分類の例がある。

## 目的・背景

- モデルを切り替え可能な型付きエージェントループを構築するためのSDK。READMEではプロバイダー障害時のフォールバックも説明されている。

## 依存関係

- 基本例は pydantic-ai を使用する。Coderの例では pydantic-ai-harness[coder] も追加する。モデル利用には選択したプロバイダーの設定が必要となる。

## 実行条件

- READMEの導入例は uv を使用する。Coderにはワークスペースが必要で、例では LocalWorkspace('.') を指定する。OSとPythonの最低バージョンは添付READMEから確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では uv add pydantic-ai で追加し、Agent にモデル名と output_type を指定する。必要に応じて @agent.tool で関数を登録し、run_sync() の結果から output を取得する。

## 変更履歴

- 2026-12-20: 初回登録
