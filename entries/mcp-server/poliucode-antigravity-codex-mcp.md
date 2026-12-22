---
name: "Antigravity Model Hub (antigravity-codex-mcp)"
genre: "mcp-server"
url: "https://github.com/poliucode/antigravity-codex-mcp"
repo: "poliucode/antigravity-codex-mcp"
license: "MIT"
stars: 174
language: "Python"
created: "2026-11-29"
updated: "2026-12-15"
forks: 17
open_issues: 0
commits_30d: 39
commit_cadence: "daily"
commits_90d: 39
size_kb: 15214
archived: false
flags: ["unverified"]
risk_notes: "READMEは子エージェントの応答遅延を「大幅に低減」と説明しているが、README内に比較条件や測定値はなく、効果は未確認。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/Ryrenz/status/2134259705530741216"]
fetched_at: "2026-12-21T20:53:04.639156+00:00"
---

# Antigravity Model Hub (antigravity-codex-mcp)

## 出来ること

- READMEによると、Antigravityから本機CodexやDeepSeek、OpenAI互換モデルを利用し、質問・コーディングタスクのモデル選択、タスク状態の追跡、モデル利用状況の表示を行うMCPサーバー。Model HubとTask Statusの画面も提供すると説明されている。

## 目的・背景

- READMEでは、Antigravityをオーケストレーターとして、本機のCodex app-serverや任意のOpenAI互換サービスへ接続する構成を示している。モデルのルーティング、セッションごとのタスク状態、アカウント利用状況をまとめて扱うことを目的としている。

## 依存関係

- README記載の導入条件はPython 3.11以上、外部Python依存なし。サービス実行時にNode.jsは不要と説明されている。Codex連携には本機へのOpenAI公式Codexのインストールとログインが必要。

## 実行条件

- READMEはAntigravityのMCP設定にサーバーを登録し、`run_server.py`を起動する構成を案内している。必要に応じてDeepSeekやOpenAI互換サービスをモデル源として設定できる。第三者サービスに送る内容はユーザーが設定・許可したものとREADMEに記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順: Python 3.11以上とログイン済みのCodexを用意し、`git clone --branch v5.0.0 --depth 1 https://github.com/poliucode/antigravity-codex-mcp.git`で取得。リポジトリ内で`python run_server.py --doctor`を実行し、READMEの例に従って`~/.gemini/config/mcp_config.json`の`codex`サーバーに`run_server.py`の絶対パスを設定する。AntigravityのMCPサーバーを再起動してModel Hubを開く。

## 変更履歴

- 2026-12-22: 初回登録
