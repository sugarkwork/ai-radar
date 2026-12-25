---
name: "Uni2TS"
genre: "finance-quant"
url: "https://github.com/SalesforceAIResearch/uni2ts"
repo: "SalesforceAIResearch/uni2ts"
flags: ["low-quality", "unverified"]
risk_notes: "READMEの既定実行例で参照されるMoirai2ForecastとMoirai2Moduleのimportが掲載コードに見当たらない。 READMEのGetting Startedは既定値がmoirai2だが、掲載コードにはMoirai2ForecastとMoirai2Moduleのimportがない。掲載例をそのまま実行できるとは限らない。金融データでの予測精度や取引収益性は添付READMEから確認できない。"
stars: 1645
forks: 225
open_issues: 52
size_kb: 8769
language: "Jupyter Notebook"
created: "2024-02-07"
updated: "2026-06-02"
archived: false
license: "Apache-2.0"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/AKhomssi/status/2135956633935380598"]
fetched_at: "2026-12-25T02:33:01.916426+00:00"
---

# Uni2TS

## 出来ること

- READMEによると、Moirai系列を用いた時系列のゼロショット予測、事前学習済みモデルの微調整、評価、事前学習を扱う。PandasのデータをGluonTS形式に変換し、ローリング評価用の窓を生成する例がある。

## 目的・背景

- 時系列Transformerの研究と応用に向け、学習から推論・評価までを共通の枠組みで扱うPyTorchベースのライブラリ。市場データなどへの応用を検討できるが、売買判断や収益性を保証するものではない。

## 依存関係

- PyTorchを基盤とし、推論例ではGluonTS、pandas、Hugging Face Hub、Matplotlibを使用。データ読み込みにはHugging Face datasets、CLI設定にはHydraを使用するとREADMEに記載されている。

## 実行条件

- READMEはvirtualenvとシェルでの有効化手順、PyPIまたはソースからの導入方法を提示。推論例はHugging Face Hubからモデル重みを取得する構成。OSごとの対応範囲、Pythonの厳密なバージョン、必要メモリやGPU要件は添付範囲では不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 仮想環境を用意して `pip install uni2ts` で導入する。READMEのGetting Startedを参照し、pandasの時系列をPandasDatasetに変換して学習・評価区間に分割する。対応する事前学習済みモデルを読み込み、predictorで予測する。既定のmoirai2例には必要なimportが掲載されていない点に注意する。

## 変更履歴

- 2026-12-25: 初回登録
