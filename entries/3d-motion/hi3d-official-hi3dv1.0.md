---
name: "Hi3D v1.0"
genre: "3d-motion"
url: "https://github.com/hi3d-official/Hi3Dv1.0"
repo: "hi3d-official/Hi3Dv1.0"
license: "unknown"
stars: 837
language: "Python"
created: "2026-10-16"
updated: "2026-10-23"
forks: 80
open_issues: 5
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 9
size_kb: 13502
archived: false
flags: ["unverified"]
risk_notes: "リポジトリのライセンスはGitHub APIで不明。1536³設定は96 GB NVIDIA H20でのみ検証済みで、小容量GPUでの実行可能性や必要メモリは未確立。README記載の機能・比較結果は独立した実機検証ではない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/dextune/status/2132922390489584119"]
fetched_at: "2026-12-26T07:39:31.402533+00:00"
---

# Hi3D v1.0

## 出来ること

- 同一物体の参照画像と粗いメッシュを入力し、形状を高解像度に精細化する推論用プロジェクト。APIとCLIで実行でき、出力はgeometry-onlyの`trimesh.Trimesh`。対応解像度は512、1024、1536。学習コードと論文の評価ツールは含まれない。READMEの説明では、1536³は疎な抽出グリッドの解像度を指し、密な1536³潜在テンソルや固定のポリゴン数ではない。

## 目的・背景

- Sparc3D表現と精細化アーキテクチャを基盤に、粗いメッシュから細部のある形状を得ることを目的とする。READMEのシステム説明では、粗い形状由来の座標で条件付けした疎なフローを段階的にサンプリングし、デコードとメッシュ抽出後に形状を再ボクセル化して次の段階へ進む。

## 依存関係

- README記載の導入手順はPyTorch 2.5.0+cu124、torchvision 0.20.0+cu124、packaging、ninja、psutil、flash-attn 2.7.4.post1、およびconstraintsで指定する依存関係を使う。初回利用時にTritonメッシュカーネルをコンパイルする。条件付けエンコーダー`facebook/dinov2-large`と`openai/clip-vit-large-patch14`は初回利用時にHugging Faceから別途読み込む。

## 実行条件

- READMEの要件はLinux、Python 3.10、compute capability 8.0以上のNVIDIA GPU、導入済みPyTorchビルドに合うCUDA toolkit 12.0〜12.5。CPU推論経路はない。記載された測定環境はPython 3.10.12、PyTorch 2.5.0+cu124、CUDA toolkit 12.4.131、96 GB NVIDIA H20。1536³設定はこのGPUでのみ検証済みで、より小さいGPUでの実行可能性とピークメモリは未確立。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのPython例では、`Sparc3DPipeline.from_pretrained("hi3d-official/Hi3Dv1.0").to("cuda")`でパイプラインを読み込み、参照画像と`trimesh.load("coarse.glb", force="mesh", process=False)`で取得した粗いメッシュを渡して実行する。例では`resolution=1024`、`num_inference_steps=25`、`seed=0`を指定し、返された`result.mesh.export("refined.glb")`で保存する。CLI例は`python demo/refine_mesh.py --model hi3d-official/Hi3Dv1.0 --image input.png --coarse-mesh coarse.glb --output refined.glb --resolution 1024 --num-inference-steps 25 --seed 0`。

## 変更履歴

- 2026-12-26: 初回登録
