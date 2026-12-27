---
name: "MMView"
genre: "eval"
url: "https://github.com/yandex-research/mmview"
repo: "yandex-research/mmview"
license: "MIT"
stars: 89
language: "Python"
created: "2026-12-23"
updated: "2026-12-25"
forks: 9
open_issues: 0
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 3
size_kb: 1097
archived: false
flags: ["unverified"]
risk_notes: "READMEは論文の結果やベンチマーク順位を紹介していますが、この確認では独立に検証していません。完全なK>0実行の環境・データ要件はREADMEから確定できないため、GPU再現条件はREPRODUCE.mdを含む資料での確認が必要です。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/KOF97AI/status/2136969725087477985"]
fetched_at: "2026-12-27T04:59:00.547361+00:00"
---

# MMView

## 出来ること

- マルチモーダル表形式データを8ビューに割り当てるアンサンブル方式の研究用コード。先頭Kビューは個別に微調整したLoRAアダプター、残りは凍結したエンコーダー層を使用し、READMEではK=0〜8と4アダプター混合方式を比較対象としている。全80データセット、2種類のエンコーダーサイズ、6つの公式foldを含む事前計算済み埋め込みも案内されている。ベンチマーク上の効果や順位はREADMEの説明であり、独立検証はしていない。

## 目的・背景

- テキスト・画像・構造化フィールドを含むマルチモーダル表形式学習において、LoRAで調整したビューと凍結エンコーダーのビューをアンサンブルする手法を扱う。READMEは論文「Mixing Beats Cross-Fitting: Multiview Ensembles for Multimodal Tabular Learning」の付随コードと位置づけている。

## 依存関係

- READMEに記載されたCPUでの図表再生成手順はPython 3.11または3.12、uv、requirements-figures.txtを使う。別環境でarXiv版の描画を再現するコマンドではMatplotlib 3.11.2、NumPy 2.3.1、pandas 2.3.1、SciPy 1.16.0を指定している。

## 実行条件

- README記載の図表再生成はCPUで実行でき、同梱CSVのみを必要とする。完全な実験再現のGPU設定とデータ要件はREADMEからは確認できず、READMEはREPRODUCE.mdを参照している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリのルートで以下を実行すると、実行グリッドと6-fold平均誤差を確認し、図6点とLaTeX表5点をfigures/に生成する。`uv venv --python 3.11`、`source .venv/bin/activate`、`uv pip install -r requirements-figures.txt`、`python tests/test_results.py`、`python bin/make_figures.py`。出力先は`--out DIR`で変更できる。

## 変更履歴

- 2026-12-27: 初回登録
