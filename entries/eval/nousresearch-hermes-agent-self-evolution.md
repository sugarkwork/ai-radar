---
name: "Hermes Agent Self-Evolution"
genre: "eval"
url: "https://github.com/NousResearch/hermes-agent-self-evolution"
repo: "NousResearch/hermes-agent-self-evolution"
license: "MIT"
stars: 6150
language: "Python"
created: "2026-03-09"
updated: "2026-12-25"
forks: 765
open_issues: 75
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 2875
archived: false
flags: ["unverified"]
risk_notes: "READMEの手順は文書上の説明であり、ここでは実行確認していない。作者が報告する評価結果は独立実測ではない。実際のモデル品質や費用は、利用するモデル、プロバイダー、設定、評価データに依存する。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/GitTrend0x/status/2132324743885848884"]
fetched_at: "2026-12-26T21:57:03.706314+00:00"
---

# Hermes Agent Self-Evolution

## 出来ること

- Hermes Agent向けに、スキル、ツール説明、システムプロンプトの改善候補を探索する。READMEでは、DSPyでスキルを実行し、GEPAが失敗例のフィードバックを使って指示を改訂すると説明している。元のファイルは既定で変更されず、条件を満たした評価後に `--apply` でローカルのスキルを置き換えられる。変更のコミット、PR作成、Hermes Agentへのデプロイは行わない。

## 目的・背景

- 単一の合否スコアでは、個別には有効な修正を組み合わせた際に新しい回帰が生じても見落とす場合がある。READMEの例では、既知の結果を使って修正の組み合わせを比較し、保持された合格項目と失われた項目を確認する。評価データに含めなかった要件は検査されない。

## 依存関係

- READMEのオフライン例はPython 3.10以降と開発用依存関係のインストールを示す。ライブ実行では選択したプロバイダーへ入力が送られ、機密性のある成果物がローカルに保存されることがある。プロバイダーアクセスやモデル品質はオフラインのドライランでは確認されない。

## 実行条件

- リポジトリをcloneし、仮想環境を作成して `python -m pip install -e ".[dev]"` を実行する。READMEはLinux/macOS向けの仮想環境有効化コマンドとPowerShellの代替を掲載している。例のオフライン検証はモデル、APIキー、Hermes checkoutなしで実行できる。APIを使うデモは別途案内されており、モデル呼び出し費用が発生し得る。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `python -m evolution.core.dataset_builder audit examples/golden-datasets/demo-skill` でデモデータセットを監査する。
2. `python -m evolution.skills.evolve_skill --skill examples/hermes-agent-fixture/skills/testing/demo-skill --eval-source golden --dataset-path examples/golden-datasets/demo-skill --dry-run` を実行する。これはローカル設定を確認するだけで、プロバイダー接続やモデル品質は確認しない。
3. 実験結果では `skill.diff`、`metrics.json`、元ファイルと進化後ファイルを確認し、評価器が評価した内容、使用モデル、呼び出し回数を点検する。

## 変更履歴

- 2026-12-26: 初回登録
