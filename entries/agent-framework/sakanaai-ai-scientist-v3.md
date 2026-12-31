---
name: "The Agentic Scientist"
genre: "agent-framework"
url: "https://github.com/SakanaAI/AI-Scientist-v3"
repo: "SakanaAI/AI-Scientist-v3"
license: "Apache-2.0"
stars: 930
language: "Python"
created: "2026-10-11"
updated: "2026-12-28"
forks: 127
open_issues: 9
commits_30d: 52
commit_cadence: "daily"
commits_90d: 100
size_kb: 2829
archived: false
flags: ["unverified"]
risk_notes: "READMEは入力された抜粋の範囲で確認。GPUタスクの具体的な要件はプリセットに依存し、全プリセットの必要GPU数や追加条件はこの抜粋だけでは不明。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/SakanaAILabs/status/2125977173454733622"]
fetched_at: "2026-12-31T22:06:04.424937+00:00"
---

# The Agentic Scientist

## 出来ること

- `task.md`に基づき、coding agentが研究案の提案、実験、タスク基準による評価と反復を行い、その後ベースライン・アブレーション、最終評価、事後分析、論文作成を実行する。各段階の出力は1つのrun directoryに保存される。READMEは実行エージェントに全ツール権限が渡り任意コマンドを実行し得ると説明している。

## 目的・背景

- coding agentをAI研究者として扱い、タスク記述から実験と論文までを一連のパイプラインで進めるプロジェクト。READMEでは、研究タスクの実験・評価・論文化を統一されたrun directory内で管理する構成を説明している。

## 依存関係

- README記載の推奨構成ではDockerを使い、リポジトリのルートで `docker build -t agentic-scientist/agent-cli:latest -f src/docker/agent-cli/Dockerfile .` を実行してagent imageを構築する。Python 3.11以上とuvが必要で、`uv sync`により環境を作成する。agentが必要とするAPIキー等をルートの`.env`に置く。ホスト上でコンテナを使わず実行する場合は、使用するagentのCLI、Git、Node.jsを導入する。

## 実行条件

- READMEのquickstartは `agsci run examples/circpack`。これはCPUのみのcircle-packing例を既定の6段階で実行する。`--dry-run`で構成検証と実行予定コマンドの表示ができる。GPUはGPU task presetでのみ必要とされ、可視GPUがpresetの指定と一致しない場合、compute phaseは開始されない。エージェント実行にはAPIキーまたはClaude loginなど選択したagentに必要な認証が関係する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Dockerをインストールし、README記載の`docker build`コマンドでagent imageを構築する。次にPython 3.11以上とuvを用意して `uv sync` を実行し、選択したagentが使う認証情報をルートの`.env`に設定する。初回は `agsci doctor examples/circpack`、`agsci run examples/circpack --dry-run` で確認後、`agsci run examples/circpack` を実行する。READMEは実行を信頼できるタスクと資料に限定し、Docker内で行うよう注意している。

## 変更履歴

- 2026-12-31: 初回登録
