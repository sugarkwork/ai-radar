---
name: "PuLID"
genre: "image-gen"
url: "https://github.com/ToTheBeginning/PuLID"
repo: "ToTheBeginning/PuLID"
license: "Apache-2.0"
stars: 3564
language: "Python"
created: "2024-04-17"
updated: "2025-07-31"
forks: 275
open_issues: 160
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 4134
archived: false
flags: ["unverified"]
risk_notes: "READMEの機能・品質に関する説明は作者による記述で、独立した実機検証ではありません。実用性や再現性は未確認です。"
type: "repo"
added: "2026-12-16"
first_seen: "2026-12-16"
sources: ["https://x.com/Karloeb0/status/2132977757197905929"]
fetched_at: "2026-12-16T15:03:48.910341+00:00"
---

# PuLID

## 出来ること

- PuLIDは、SDXLおよびFLUXをベースモデルとする画像生成向けのIDカスタマイズ手法・モデルです。READMEのModel Zooでは、PuLID-v1とv1.1をSDXL向け、PuLID-FLUX-v0.9.0とv0.9.1をFLUX向けとして掲載しています。作者はv1.1で互換性・編集性・顔の自然さ・類似度が改善し、FLUX v0.9.1でID類似度が改善したと説明しています。これらは作者の説明で、独立実測ではありません。

## 目的・背景

- READMEは論文「PuLID: Pure and Lightning ID Customization via Contrastive Alignment」を紹介し、SDXLおよびFLUX向けのモデルと推論方法を案内しています。

## 依存関係

- README記載の要件はPython 3.9以上、PyTorch 2.0以上です。flux-dev-fp8を使う場合はPyTorch 2.4.1以上が必要とされています。通常のrequirements.txtはXLまたはflux-bf16向け、requirements_fp8.txtはflux-fp8向けとして案内されています。

## 実行条件

- READMEはAnacondaまたはMinicondaの利用を推奨し、conda環境を作成して依存パッケージをインストールする手順を掲載しています。FLUX向けでは、作者が16GB GPUで実行可能と記載し、ローカルGradioデモについて12GB GPU対応も記載しています。実行条件の詳細はモデルや設定によって異なる可能性があり、実機での再現性は未確認です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式リポジトリをcloneし、Python 3.10のconda環境を作成して有効化します。flux-fp8を使わない場合は`pip install -r requirements.txt`、使う場合は`pip install -r requirements_fp8.txt`を実行します。PuLID-v1は`python app.py`、v1.1は`python app_v1.1.py --base BASE_MODEL`で起動する手順がREADMEにあります。v1.1のBASE_MODEL例は`RunDiffusion/Juggernaut-XL-v9`と`Lykon/dreamshaper-xl-lightning`です。

## 変更履歴

- 2026-12-16: 初回登録
