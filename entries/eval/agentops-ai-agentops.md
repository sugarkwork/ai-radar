---
name: "AgentOps"
genre: "eval"
url: "https://github.com/AgentOps-AI/agentops"
repo: "AgentOps-AI/agentops"
license: "MIT"
stars: 6043
language: "Python"
created: "2023-08-15"
updated: "2026-06-25"
forks: 674
open_issues: 214
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 177625
archived: false
flags: ["unverified"]
risk_notes: "提供された計測値では直近30日・90日のコミットはいずれも0件で、更新日は2026-06-25です。現在の保守状況や各統合の最新対応状況は、このREADMEだけでは確認できません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/AKhomssi/status/2136742562962485277"]
fetched_at: "2026-12-26T15:13:07.856746+00:00"
---

# AgentOps

## 出来ること

- READMEでは、AIエージェントの実行を観測・評価・監視する開発者向けツールとして説明されています。セッションリプレイ、ステップ単位の実行グラフ、LLM利用コストの追跡、エージェントのデバッグ機能が挙げられています。

## 目的・背景

- エージェントの実行状況や失敗を調べ、プロトタイプから本番運用までの開発・評価・監視を支援する目的がREADMEに記載されています。

## 依存関係

- READMEのクイックスタートでは `pip install agentops` を案内しています。OpenAI Agents SDKのPython統合例では `pip install openai-agents`、TypeScript統合例では `npm install agentops @openai/agents` が示されています。

## 実行条件

- READMEにはPythonおよびTypeScript向けの統合例があります。セッション解析の例ではAgentOpsクライアントを初期化し、ダッシュボード閲覧にはAPIキー取得が案内されています。完全なアプリとバックエンドをセルフホストする手順は `app/README.md` に誘導されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Python環境で `pip install agentops` を実行し、プログラムの開始時に `agentops.init(<APIキー>)`、終了時に `agentops.end_session('Success')` を呼び出す例がREADMEにあります。

## 変更履歴

- 2026-12-26: 初回登録
