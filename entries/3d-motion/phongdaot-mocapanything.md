---
name: "MoCapAnything V2"
genre: "3d-motion"
url: "https://github.com/phongdaot/MocapAnything"
flags: ["unverified"]
risk_notes: "READMEによると、本リリースは論文実験を生成した元研究コードではなくクリーンな再実装で、論文の結果との違いはRUN.mdに記載されている。ライセンスはリポジトリAPIでunknown。READMEだけでは利用条件を確定できない。 GitHub APIでライセンスを確認できていません。"
repo: "phongdaot/MocapAnything"
stars: 560
forks: 66
open_issues: 2
size_kb: 6195
language: "Python"
created: "2026-04-11"
updated: "2026-09-04"
archived: false
license: "unknown"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/cutetoxicguy/status/2136265683055124534"]
fetched_at: "2026-12-25T17:29:49.976857+00:00"
---

# MoCapAnything V2

## 出来ること

- READMEでは、単眼動画と参照スケルトンから関節回転を直接予測し、BVH向けの回転を出力するV2モデルとして説明されている。人、動物、物体、独自リグを対象にし、テンプレート固有の人体モデルに依存しないとしている。`video2pose2rot`が主モデルで、内部の`video2pose`と`pose2rot`は個別にも実行できる。

## 目的・背景

- READMEは、任意のスケルトン向けエンドツーエンドモーションキャプチャを目的として掲げる。リリースは論文実験を生成した元研究コードではなく、手法のクリーンな再実装と説明されている。

## 依存関係

- READMEのクイックスタートでは、PyTorch、torchvision、NumPy、OpenCV、Pillow、Matplotlib、SciPy、scikit-image、trimesh、roma、PyYAML、tqdm、huggingface_hub、transformers、Gradio、imageio-ffmpegのインストール例を示す。重みとデモデータはHugging Faceから取得する手順。テクスチャ付き3Dメッシュの描画にはBlender 4.x/5.xが任意で必要。

## 実行条件

- データセットの前処理は推論に不要とREADMEに記載。CLI例は`python inference/video2pose2rot.py --config demo/configs/demo_zoo.yaml`、対話デモ例は`python demo/app.py`。Blenderなしでもpose `.npy`、BVH、スケルトン動画を出力できる。背景除去モデル`briaai/RMBG-1.4`とDINOv2は初回利用時にダウンロードされる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の流れは、依存パッケージをインストールし、`hf download kehong/MoCapAnythingV2-weights --local-dir ./checkpoints`と`hf download kehong/MoCapAnythingV2-data-sample --repo-type dataset --local-dir ./demo/data`で重みとデモデータを取得してから、`python inference/video2pose2rot.py --config demo/configs/demo_zoo.yaml`を実行する。独自のリグ付きFBXは、READMEの例では`bash examples/custom_rig/run.sh MyRig`で前処理し、その後`python -m inference.video2pose2rot --config examples/custom_rig/inference.yaml`を実行する。

## 変更履歴

- 2026-12-25: 初回登録
