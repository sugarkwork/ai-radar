---
name: "iFixAi"
genre: "agent-framework"
url: "https://github.com/ifixai-ai/iFixAi"
repo: "ifixai-ai/iFixAi"
license: "Apache-2.0"
stars: 47595
language: "Python"
created: "2026-04-27"
updated: "2026-12-01"
forks: 1831
open_issues: 13
commits_30d: 47
commit_cadence: "daily"
commits_90d: 100
size_kb: 30723
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/awe0_io/status/2120521912468267249"]
fetched_at: "2026-12-03T12:16:20.623453+00:00"
---

# iFixAi

## 出来ること

- AIエージェントを業務シミュレーション内で監査し、役割や権限を越える依頼を含むリクエストへの応答を判定します。結果には依頼内容とエージェントの行動が示されます。READMEでは、デモエージェントによる実行と、チャットエンドポイントを持つ独自エージェントの監査方法を案内しています。

## 目的・背景

- エージェントが業務上の意図や権限を尊重するか、依頼されていない操作をしないかを検査するための独立監査ツールとして説明されています。READMEのデモシナリオは説明用の例です。

## 依存関係

- Python 3.10以上が必要です。実監査では、エージェントとは異なるプロバイダーの判定モデルを使うとREADMEに記載されています。

## 実行条件

- デモはAPIキーなしで実行でき、組み込みのデモエージェント、定型応答、定型評価を使用します。実エージェントを監査する場合はチャットエンドポイントが必要です。OpenAI互換エンドポイントはそのまま利用でき、その他の形式はPythonで接続します。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Python 3.10以上の仮想環境で `pip install ifixai` を実行し、`ifixai author reference -o reference.yaml`、`ifixai validate reference.yaml`、`ifixai run --provider mock --eval-mode self --fixture reference.yaml` の順に実行します。Windowsでは `py -m venv .venv` と `.venv\Scripts\activate` を使用します。

## 変更履歴

- 2026-12-04: 初回登録
