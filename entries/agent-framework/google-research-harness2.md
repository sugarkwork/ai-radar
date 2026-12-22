---
name: "Harness²"
genre: "agent-framework"
url: "https://github.com/google-research/harness2"
repo: "google-research/harness2"
flags: ["unverified"]
risk_notes: "unverified。性能向上は著者の報告で、独立再現は未確認。投稿にある書き換え役の既定モデルと具体的なスコア内訳はREADMEでは確認できない。評価時は公開採点基準へのアクセスを防ぐネットワーク制限が必要。"
stars: 31289
forks: 3103
open_issues: 233
size_kb: 7254
language: "Python"
created: "2026-10-06"
updated: "2026-11-02"
archived: false
license: "Apache-2.0"
commits_30d: 0
commits_90d: 21
commit_cadence: "monthly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/opensourcelab9/status/2134780888131199195"]
fetched_at: "2026-12-21T08:05:21.112865+00:00"
---

# Harness²

## 出来ること

- モデルの重みを固定したまま、プロンプト、ガードレール、メモリ、ツール指針、サブエージェント、スキル、スクリプト、プラグインを改善する。並列・逐次の再帰処理とOpenCode・Codex実行をサポートする。

## 目的・背景

- 同じ課題で候補を実行し、正解データを使わずに挙動の差から変更を組み合わせる。採用した構成と根拠のある教訓を次の課題に引き継ぐ。著者はWorkBuddy-Benchで最大11.5ポイント、JobBenchで4.5ポイントの改善を報告している。

## 依存関係

- Linux、Python 3.12、uv。モデルを使うベンチマークにはNode.js 20以上、Google Cloud CLIが必要。LABにはPandocとPoppler、WorkBuddy-BenchにはDockerが必要。

## 実行条件

- デモはモデル認証情報不要。モデルを使う実行ではVertex AIのプロジェクトとモデルIDを設定し、API料金が発生する。ライセンスはApache 2.0。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリ直下で実行する。
```bash
uv venv --python 3.12 .venv
source .venv/bin/activate
uv pip install -e '.[render]'
harness2-demo --output runs/demo --k 2
```
LABを実行する場合は依存関係を導入し、`.env.example`を`.env`にコピーしてモデル設定を編集する。`gcloud auth application-default login`で認証後、以下を実行する。
```bash
harness2-setup lab
harness2-check --bench lab
harness2 --bench lab --k 1 --mode parallel --only-domains antitrust-competition --max-tasks 1
harness2-judge --bench lab --k 1 --mode parallel
harness2-report --bench lab --k 1 --mode parallel
```
採点・報告では実行時の対象条件を一致させる。課題選択の事前確認には`--dry-run`を使う。

## 変更履歴

- 2026-12-22: 初回登録
