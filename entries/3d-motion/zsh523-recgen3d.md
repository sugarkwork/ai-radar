---
name: "RecGen3D"
genre: "3d-motion"
url: "https://github.com/zsh523/RecGen3D"
repo: "zsh523/RecGen3D"
license: "unknown"
stars: 127
language: "Python"
created: "2026-04-01"
updated: "2026-09-19"
forks: 4
open_issues: 3
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 53905
archived: false
flags: ["unverified"]
risk_notes: "README記載の検証環境はPython 3.10、CUDA 12.1、PyTorch 2.5.1、RTX 4090（24 GB）です。他の構成は検証済みとされていません。モデル重みを含む配布物のライセンス・利用条件は、提示されたREADMEから確認できません。実機での動作や再現性は独立確認していません。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/cutetoxicguy/status/2131992519466447248"]
fetched_at: "2026-12-27T03:50:05.125641+00:00"
---

# RecGen3D

## 出来ること

- 背景を除去した単一物体のRGBA PNGを2〜8視点分入力し、三角形メッシュを生成します。出力にはメッシュ（PLY、または指定によりglTF）と、生成を条件付けたStage 1の4096点のcanonical point cloudが含まれます。中間出力を指定するとStage 1の再構成も保存できます。

## 目的・背景

- READMEでは、疎な複数視点からの再構成と生成の長所を組み合わせ、共有canonical space上で再構成結果を幾何学的な条件として生成に使う方式と説明されています。ベンチマーク上の比較改善はREADMEが述べる著者側の報告であり、ここでは独立に検証していません。

## 依存関係

- READMEの導入手順ではPyTorchとtorch-clusterを先に導入し、その後requirements.txtをインストールします。torch-clusterは必須で、PyTorchとCUDAのビルドに合うwheelが必要とされています。写真の前処理にはrequirements-extra.txtとBiRefNetが案内されています。

## 実行条件

- README記載の検証構成はPython 3.10、CUDA 12.1、PyTorch 2.5.1、単一のRTX 4090（24 GB）です。別のCUDA/PyTorch構成向けの変数も用意されていますが、READMEではこの組み合わせだけが検証済みとされています。独自画像は背景除去済みの単一物体RGBA PNGが必要です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順は、リポジトリをcloneし、`bash install.sh`でconda環境を作成して有効化、`bash scripts/download_weights.sh`で重みを取得した後、`python inference.py --ckpt pretrained_weights/recgen3d/recgen3d.safetensors --images path/to/view_*.png --name my_object --output outputs/`を実行する流れです。入力画像の前処理には`python scripts/preprocess_images.py --input path/to/photos --output examples/data/my_object`を案内しています。

## 変更履歴

- 2026-12-27: 初回登録
