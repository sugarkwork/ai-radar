---
name: "IDM-VTON"
genre: "image-gen"
url: "https://github.com/yisol/IDM-VTON"
repo: "yisol/IDM-VTON"
license: "unknown"
stars: 5294
language: "Python"
created: "2024-03-20"
updated: "2026-10-27"
forks: 824
open_issues: 159
commits_30d: 0
commit_cadence: "stale"
commits_90d: 1
size_kb: 22104
archived: false
flags: ["unverified"]
risk_notes: "GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/0xclayo/status/2135013039644496187"]
fetched_at: "2026-12-22T07:46:38.493087+00:00"
---

# IDM-VTON

## 出来ること

- 公式READMEでは、拡散モデルによる仮想試着画像の生成を説明しています。VITON-HDとDressCodeを使った推論手順、およびローカルGradioデモの起動手順があります。

## 目的・背景

- READMEは、このリポジトリを論文「Improving Diffusion Models for Authentic Virtual Try-on in the Wild」の公式実装と説明しています。

## 依存関係

- READMEの手順では、`environment.yaml`からconda環境を作成します。学習にはIP-AdapterのSDXL用事前学習済みアダプターとimage encoderも必要とされています。ローカルデモにはhuman parsing用チェックポイントの配置が案内されています。

## 実行条件

- READMEの案内では、VITON-HDまたはDressCodeのデータセットを用意し、指定のディレクトリ構成に配置して推論します。Gradioデモは、必要なチェックポイントを`ckpt`以下に配置後、`python gradio_demo/app.py`で起動します。必要なハードウェア条件はREADMEに明記されていません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリをcloneし、`conda env create -f environment.yaml`、`conda activate idm`を実行します。VITON-HDのデータをREADME記載の構成で配置した後、`accelerate launch inference.py --width 768 --height 1024 --num_inference_steps 30 --output_dir result --unpaired --data_dir DATA_DIR --seed 42 --test_batch_size 2 --guidance_scale 2.0`で推論する手順が示されています。ローカルデモは必要なチェックポイントを配置して`python gradio_demo/app.py`を実行します。

## 変更履歴

- 2026-12-22: 初回登録
