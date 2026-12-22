---
name: "Bringing Old Photos Back to Life"
genre: "image-gen"
url: "https://github.com/microsoft/Bringing-Old-Photos-Back-to-Life"
repo: "microsoft/Bringing-Old-Photos-Back-to-Life"
license: "MIT"
stars: 15677
language: "Python"
created: "2020-06-24"
updated: "2023-10-26"
forks: 2073
open_issues: 109
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 41892
archived: true
flags: ["unverified"]
risk_notes: "READMEは主に研究目的で、実行性能を最適化していないと説明しています。また、256×256画像で事前学習したモデルのため、任意の解像度では期待どおりに動作しない場合があります。実用上の再現性や現在の環境での動作は未確認です。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/0xclayo/status/2135013039644496187"]
fetched_at: "2026-12-22T07:48:18.466695+00:00"
---

# Bringing Old Photos Back to Life

## 出来ること

- 古い写真の劣化を修復するPyTorch実装です。READMEには、傷のない写真、傷のある写真、高解像度で傷のある写真向けの実行例があり、顔領域を補正するFace Enhancementも説明されています。

## 目的・背景

- CVPR 2020およびTPAMI 2022の古い写真修復研究に基づく公式実装として公開されています。READMEは主に研究目的のリポジトリと説明しています。

## 依存関係

- READMEでは、Ubuntu、NVIDIA GPU、CUDAを備えた環境でテストしたとし、Python 3.6以上を要求しています。依存パッケージは `pip install -r requirements.txt` でインストールする手順です。

## 実行条件

- 事前学習済みモデルをダウンロードして所定のディレクトリに展開し、依存関係をインストールします。READMEではGPU指定に `--GPU 0` などを使い、CPUでは `--GPU -1` としています。任意の解像度では理想的に動作しない場合があると記載されています。

対応言語: 自然言語の入出力を提供する機能ではなく、画像修復用のコマンドライン実装です。自然言語対応言語の記載は確認できません。（出典: https://github.com/microsoft/Bringing-Old-Photos-Back-to-Life）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- セットアップ後、傷のない写真は `python run.py --input_folder [入力フォルダ] --output_folder [出力先] --GPU 0` で実行します。傷のある写真では `--with_scratch`、高解像度で傷のある写真ではさらに `--HR` を指定します。READMEは絶対パスの使用を勧め、最終結果は `output_path/final_output/` に保存されるとしています。

## 変更履歴

- 2026-12-22: 初回登録
