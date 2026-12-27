---
name: "Rigel3D"
genre: "3d-motion"
url: "https://huggingface.co/nchatzis/Rigel3D"
model: "nchatzis/Rigel3D"
license: "MIT（コード。モデル重みへの適用は不明）"
downloads: 0
likes: 0
created: "2026-11-23"
updated: "2026-11-23"
flags: ["unverified"]
risk_notes: "Hugging Faceのモデルページにはモデルカードがなく、重みの利用ライセンスは確認できない。GitHubのMIT LICENSEが対象とするのはsoftware and associated documentation filesで、モデル重みへの適用は明記されていない。README記載のテスト環境はLinux、Python 3.10、PyTorch 2.4.0、CUDA 11.8、NVIDIA GPU（VRAM 24 GB以上）。"
type: "model"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/cutetoxicguy/status/2132052912331211066"]
fetched_at: "2026-12-27T02:05:41Z"
---

# Rigel3D

## 出来ること

- 単一画像からテクスチャ付き3Dメッシュ、スケルトン、スキニングウェイト、関節ラベルを生成し、リグ付きGLBまたはFBXとして出力する。`--labels` で関節名の語彙を指定できる。公式プロジェクトページには生成アセットへのMixamoモーションのリターゲット例がある。

## 目的・背景

- 形状とリグ構造を結び付けて扱い、画像条件付きでアニメーション用3Dアセットを生成する研究プロジェクト。公式ページは、表面とスケルトンの表現を共同でデコードしてメッシュ、骨格、スキニングウェイトを得ると説明している。作者の記載する限界として、極端なポーズや特定の動作意図では変形が崩れることがあり、遮蔽や曖昧な入力では関節の欠落、余分な枝、接続の不完全さが起こりうる。

## 収録ファイル

- 指定Hugging FaceページはSafetensors形式のモデルリポジトリとして掲載され、モデルカードはない。公式READMEによると、リポジトリには推論パイプライン用フォルダ `rigel3d-image`、`rigel3d-image-ada`、`rigel3d-image-ada-duet`、`rigel3d-image-parent`、`rigel3d-image-parent-duet` がある。コード側の主要ファイルとして `example.py`、`export_glb.py`、`export_fbx.py` が掲載されている。

## 実行条件

- 公式READMEに記載されたテスト環境はLinux、Python 3.10、PyTorch 2.4.0、CUDA 11.8、NVIDIA GPU（VRAM 24 GB以上）。依存にはflash-attn、spconv、kaolin、nvdiffrast等が含まれる。FBX出力にはBlender 4.xが必要で、GLB出力には不要。初回利用時にDINOv2を取得し、透過チャンネルのない画像では背景除去モデルも取得する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式READMEの例: `python example.py --image path/to/image.png --pipeline nchatzis/Rigel3D/rigel3d-image --output_dir outputs/example`。GLB出力は `python export_glb.py --image path/to/image.png --pipeline <pipeline> --output outputs/character.glb`、FBX出力は `python export_fbx.py --image path/to/image.png --pipeline <pipeline> --output outputs/character.fbx`。`--labels` で関節名リストを指定でき、`--no_labels` でラベル付けを省略できる。

## 変更履歴

- 2026-12-27: 初回登録
