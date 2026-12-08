---
name: "Mini-Coding-Agent"
genre: "coding-agent"
url: "https://github.com/rasbt/mini-coding-agent"
repo: "rasbt/mini-coding-agent"
license: "Apache-2.0"
stars: 1267
language: "Python"
created: "2026-04-02"
updated: "2026-04-07"
forks: 245
open_issues: 10
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 65
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 実行条件。"
type: "repo"
added: "2026-12-08"
first_seen: "2026-12-08"
sources: ["https://x.com/xiaomovps/status/2129926785496416745"]
fetched_at: "2026-12-08T06:37:35.256637+00:00"
---

# Mini-Coding-Agent

## 出来ること

- READMEでは、ローカルのコーディングエージェントとして、作業領域の情報収集、構造化ツールと承認制御、長い出力や会話履歴の整理、会話の保存・再開、制限付きサブエージェントへの委任を挙げている。

## 目的・背景

- コーディングエージェントの構成要素を小さな実装で示すプロジェクト。READMEは、堅牢性よりも読みやすさを重視すると説明している。

## 依存関係

- Python標準ライブラリ以外のPython実行時依存関係はない。モデルバックエンドにOllamaを使い、Ollama本体とローカルに取得したモデルが必要。`uv`は任意で、環境管理とCLIエントリーポイントに使える。

## 実行条件

- Python 3.10以降、インストール済みのOllama、ローカルに取得済みのOllamaモデルが必要。README記載の既定モデルは`qwen3.5:4b`。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順は、Ollamaをインストールし、`ollama serve`でサーバーを起動、別の端末で`ollama pull qwen3.5:4b`を実行する。その後リポジトリを取得して、`uv run mini-coding-agent`または`python mini_coding_agent.py`で起動する。既定の承認モードは`ask`。

## 変更履歴

- 2026-12-08: 初回登録
