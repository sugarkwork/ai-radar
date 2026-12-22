---
name: "ComfyUI-FLiTo"
genre: "3d-motion"
url: "https://github.com/DenisKochetov/ComfyUI-FLiTo"
repo: "DenisKochetov/ComfyUI-FLiTo"
license: "unknown"
flags: ["unverified"]
risk_notes: "READMEは研究用途のみとし、Apple FLiToモデルと派生モデルにはApple Machine Learning Research Model License Agreementが適用されると記載。非商用の科学研究・学術開発に限られる。リポジトリのライセンスAPI情報はunknown。 GitHub APIでライセンスを確認できていません。"
stars: 8
forks: 1
open_issues: 0
size_kb: 3883
language: "Python"
created: "2026-12-18"
updated: "2026-12-19"
archived: false
commits_30d: 6
commits_90d: 6
commit_cadence: "weekly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/dextune/status/2134952017131143301"]
fetched_at: "2026-12-21T20:25:20.148488+00:00"
---

# ComfyUI-FLiTo

## 出来ること

- ComfyUI上で1枚の画像からGaussian splatを生成し、binary Gaussian PLYとして出力する。ComfyUI標準ノードを使ったsplatからのメッシュ変換とGLB保存に加え、Apple SDF MeshノードでSDFメッシュを生成する経路もREADMEに記載されている。SDF経路はfine-tuned voxel occupancy、FlexiCubes、Gaussian由来の頂点色を使う。READMEによると両メッシュ出力は頂点色付きで、UVテクスチャやPBRマテリアルはない。

## 目的・背景

- Apple FLiToをComfyUIで使う独立コミュニティ統合としてREADMEに説明されている。元のFLiToモデルにはApple Machine Learning Research Model License Agreementが適用され、READMEは研究用途のみ、非商用の科学研究・学術開発を許可すると記載している。

## 依存関係

- README記載の明示的な追加Python依存はhuggingface-hubとonnxruntime。背景除去を使う場合にONNX Runtimeが必要。ComfyUIがPyTorch、NumPy、Pillow、safetensorsを提供するとREADMEに記載されている。Apple SDF経路はPyTorch、SciPy、同梱FlexiCubesコードを使う。カスタムCUDA拡張のビルドは不要とREADMEに記載。

## 実行条件

- READMEの要件はBF16対応NVIDIA CUDA GPU、CUDA対応PyTorch、ComfyUI 0.49.0。モデルファイルは初回に自動取得され、通常の初期ダウンロードは約5.6 GB、Apple SDFノード追加分は約1.1 GBとREADMEに記載。これらの環境・容量・性能情報はREADMEの記述であり、ここでは独立検証していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ComfyUIディレクトリ内のPython環境で `git clone https://github.com/DenisKochetov/ComfyUI-FLiTo.git custom_nodes/ComfyUI-FLiTo` を実行し、`python -m pip install -r custom_nodes/ComfyUI-FLiTo/requirements.txt` を実行する。Windows portable版ではREADME記載の配置先 `ComfyUI/custom_nodes/ComfyUI-FLiTo` と `python_embeded\python.exe` を使う。ComfyUIを再起動し、`3d/FLiTo` のノードを利用する。例のワークフローは入力画像をComfyUIのinputディレクトリに置くかLoad Imageで選び、README記載のJSONワークフローを読み込んでQueueする。

## 変更履歴

- 2026-12-22: 初回登録
