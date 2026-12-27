---
name: "Rigel3D"
genre: "3d-motion"
url: "https://github.com/nchatzis/Rigel3D"
repo: "nchatzis/Rigel3D"
license: "MIT"
stars: 2
language: "Python"
created: "2026-09-30"
updated: "2026-11-30"
forks: 1
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 3
size_kb: 35680
archived: false
flags: ["unverified"]
risk_notes: "READMEには詳細なセットアップ手順、サンプル素材、パイプライン説明が未整備と記載されている。README記載の実行条件はLinux、Python 3.10、PyTorch 2.4.0、CUDA 11.8、24 GB以上のNVIDIA GPU。論文・投稿の性能や動作は独立検証していない。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/cutetoxicguy/status/2132052912331211066"]
fetched_at: "2026-12-27T02:05:23.669613+00:00"
---

# Rigel3D

## 出来ること

- 単一画像からテクスチャ付きメッシュ、スケルトン、スキニングウェイト、関節ごとの意味ラベルを生成し、リグ付き`.glb`または`.fbx`に出力する推論コード。関節ラベルを指定リストに置き換える、ラベル付けを省略する、メッシュを簡略化する、テクスチャ解像度を設定するオプションがある。

## 目的・背景

- 「Rigel3D: Rig-aware Latents for Animation-Ready 3D Asset Generation」のコード。READMEは、表面と骨が占める空間の二つの表現を用いてメッシュ、関節位置、骨階層、スキニングウェイトを生成すると説明している。

## 依存関係

- PyTorch 2.4.0、torchvision 0.19.0、CUDA関連拡張（flash-attn、spconv、kaolin、nvdiffrast）など。初回利用時にDINOv2をダウンロードし、入力画像にアルファチャンネルがない場合はrembgの背景除去モデルもダウンロードする。GPUがflash-attn非対応の場合はxformersを使う設定が案内されている。

## 実行条件

- READMEでテスト済みとされる環境はLinux、Python 3.10、PyTorch 2.4.0、CUDA 11.8、24 GB以上のNVIDIA GPU。FBX出力にはBlender 4.xが必要で、GLB出力には不要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリをサブモジュール込みで取得し、README記載の環境と依存関係を導入する。事前学習済みパイプラインを指定して、`python example.py --image path/to/image.png --pipeline <pipeline> --output_dir outputs/example`で可視化出力、または`python export_glb.py --image path/to/image.png --pipeline <pipeline> --output outputs/character.glb`でGLBを書き出す。FBXは`export_fbx.py`を使用する。

## 変更履歴

- 2026-12-27: 初回登録
