---
name: "FinBERT"
genre: "finance-quant"
url: "https://github.com/ProsusAI/finBERT"
repo: "ProsusAI/finBERT"
license: "Apache-2.0"
stars: 2327
language: "Jupyter Notebook"
created: "2019-10-30"
updated: "2026-10-12"
forks: 553
open_issues: 8
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 3
size_kb: 73
archived: false
flags: ["unverified"]
risk_notes: "READMEによるとApache-2.0が適用されるのはリポジトリ内のコード、スクリプト、ノートブックのみで、Hugging Face上の事前学習済み重みとFinancial PhraseBankデータセットは別の利用条件です。重みの条件はモデルカード、データセットの条件は配布元で確認してください。READMEは保証を付けず、公式Prosus製品ではないと記載しています。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/Jackmudr/status/2137115049101771197"]
fetched_at: "2026-12-27T10:42:16.257588+00:00"
---

# FinBERT

## 出来ること

- 金融文書のセンチメントをpositive、negative、neutralの3ラベルに分類します。`scripts/predict.py` は入力テキストの文、各ラベルのsoftmax確率、予測ラベル、positive確率とnegative確率の差から計算したセンチメントスコアをCSVに出力します。

## 目的・背景

- 金融分野のコーパスでBERTを追加学習し、金融テキストのセンチメント分類向けに調整したモデルです。READMEでは、金融テキストのセンチメント分析用として説明されています。

## 依存関係

- READMEは `environment.yml` からConda環境 `finbert` を作成して有効化する手順を案内しています。具体的な依存パッケージの一覧はここでは記載しません。

## 実行条件

- 推論はテキストファイルを入力し、既定ではHugging Faceの `ProsusAI/finbert` モデルを利用します。自分で学習したモデルを使う場合は `--model_path` を指定できます。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Conda環境を作成して有効化します。
```bash
conda env create -f environment.yml
conda activate finbert
```
テキストファイルから予測CSVを生成します。
```bash
python scripts/predict.py --text_path test.txt --output_dir output/
```

## 変更履歴

- 2026-12-27: 初回登録
