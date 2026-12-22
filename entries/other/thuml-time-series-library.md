---
name: "Time-Series-Library (TSLib)"
genre: "other"
url: "https://github.com/thuml/Time-Series-Library"
repo: "thuml/Time-Series-Library"
license: "MIT"
stars: 13179
language: "Python"
created: "2023-02-13"
updated: "2026-04-18"
forks: 2042
open_issues: 50
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 80313
archived: false
flags: ["unverified"]
risk_notes: "READMEによると、保守者は2026年4月時点で積極的な機能追加を行わず、既存ベンチマークの多くは現在の研究評価に適さない可能性があるとしている。ベースライン実装は正しいとの説明もあるが、独立検証はしていない。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/AKhomssi/status/2135120122528297327"]
fetched_at: "2026-12-21T23:43:49.549555+00:00"
---

# Time-Series-Library (TSLib)

## 出来ること

- 公式READMEでは、深層時系列分析の研究者向けライブラリとして、長期・短期予測、欠損補完、異常検知、分類の5つのタスクを扱うと説明されています。高度な時系列モデルの評価や、独自モデルの開発に使うコードベースとされています。

## 目的・背景

- 時系列モデルのベンチマークとコードベースとして公開されたプロジェクトです。READMEは、現在の研究評価では古くなったベンチマークがある可能性を挙げ、新しいベンチマークの利用を勧めています。

## 依存関係

- README本文から、プロジェクト全体の依存関係は確認できません。Mambaを使う場合は `mamba_ssm` を先にインストールするよう、READMEに記載があります。

## 実行条件

- README本文には、プロジェクト全体のOSや実行環境の要件は記載されていません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEには、ゼロショット予測を試す手段として `exp/exp_zero_shot_forecasting.py` と `scripts/long_term_forecast/ETT_script/LTSM.sh` が案内されています。README記載の案内であり、ここでは実行確認していません。

## 変更履歴

- 2026-12-22: 初回登録
