---
name: "PROLA"
genre: "other"
url: "https://github.com/mlvlab/PROLA"
repo: "mlvlab/PROLA"
stars: 11
forks: 0
open_issues: 0
size_kb: 1039
language: "Python"
created: "2026-11-08"
updated: "2026-11-08"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 5
commit_cadence: "monthly"
flags: []
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
risk_notes: ""
sources: ["https://x.com/cutetoxicguy/status/2123431102559719430"]
fetched_at: "2026-12-25T03:55:53.482479+00:00"
---

# PROLA

## 出来ること

- 粗い気象データから高解像度の気象場を予測するPSWDと、事前学習済みモデルを適応させるPROLAを実装。全球予測、ERA5からCERRAへの地域ダウンスケーリング、地域降水量予測を扱う。著者は主要設定で392万の学習可能パラメータを使用し、評価した低ランク手法より低いRMSEを報告している。

## 目的・背景

- 粗い気象場では捉えにくい空間的な細部とその時間変化を予測する。共有バックボーンの予測を空間・時間の補正ヘッドで修正し、PROLAでは主特異方向とその直交補空間に低ランクの適応枝を設ける。

## 依存関係

- Python、PyTorch。気象パイプラインにはweather追加依存関係を使用する。実データでの学習には準備済みの気象データとAuroraの事前学習済みチェックポイントが必要。

## 実行条件

- READMEではPython 3.10とPyTorch 2.5.1でテストしたと記載。CPU向けの最小例と、合成データおよび小規模なランダム初期化バックボーンを使うCPUスモークテストがある。OS要件はREADMEに記載なし。MITライセンスと第三者通知へのリンクがある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリ直下で `pip install -e .` を実行し、続いて `python examples/minimal_prola.py` を実行する。気象パイプラインを試す場合は `pip install -e '.[weather]'` の後、`python -m prola.train --config configs/pswd.yaml --smoke-test --device cpu --output-dir runs/pswd_demo`、`python -m prola.evaluate --run-dir runs/pswd_demo --device cpu` の順に実行する。

## 変更履歴

- 2026-12-25: 初回登録
