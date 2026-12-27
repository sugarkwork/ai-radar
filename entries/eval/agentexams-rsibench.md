---
name: "RSIBench"
genre: "eval"
url: "https://github.com/AgentExams/RSIBench"
repo: "AgentExams/RSIBench"
license: "Apache-2.0"
stars: 62
language: "Python"
created: "2026-12-25"
updated: "2026-12-26"
forks: 6
open_issues: 3
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 3
size_kb: 885
archived: false
flags: ["unverified"]
risk_notes: "投稿にあるモデル別のスコア変化、費用、Skillsの通過数などの実測値は、提供されたREADMEでは確認できない。投稿者の報告として扱い、独立検証済みとはみなさない。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/TiagerBao/status/2137132191448698884"]
fetched_at: "2026-12-27T20:20:57.157991+00:00"
---

# RSIBench

## 出来ること

- READMEによると、モデル重みを固定し、分離された評価環境で、CLIコーディングエージェントが自分の実行軌跡を調べてハーネスを反復変更し、未見の保留タスクへ改善を一般化できるかを評価する。pi、claude-code、codexに対応すると記載。

## 目的・背景

- エージェントが将来の実行を制御するハーネスを自ら変更したとき、固定された学習・テスト分割で改善が得られ、未見タスクにも転移するかを測る。READMEは6領域のコンテナ分離ベンチマークと、変更可能範囲の制約を説明している。

## 依存関係

- READMEの実行案内ではPython 3.12以上3.14未満とuvが必要。ライブ実行ではfullランタイムextras、DockerまたはE2B、エージェントのツールチェーン、モデル認証情報が案内されている。環境学習領域ではEdgeBench judgeサービスの起動とRSIBENCH_EDGEBENCH_JUDGE_URLの設定が必要。

## 実行条件

- README記載の基本確認手順は `uv sync --extra dev` の後、`uv run --extra dev rsibench preflight --agent pi --model gpt-5 --backend docker --dry-run --json`。ライブ実行例ではfull extrasを同期し、ツールチェーンを導入・確認してから、モデルAPIキーとベースURLを設定して `rsibench run` を実行する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのPi向けDocker実行例：1) `uv sync --extra full`、2) `uv run rsibench toolchain install --agent all`、3) `uv run rsibench toolchain verify --agent all --offline`、4) `.env.example`を参照してモデル認証情報を環境変数に設定、5) `uv run rsibench run --bench terminal --agent pi --model gpt-5 --backend docker --pi-evolution-mode source`。

## 変更履歴

- 2026-12-27: 初回登録
