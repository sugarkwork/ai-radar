---
name: "SPAR3D (Stable Point-Aware Reconstruction of 3D Objects from Single Images)"
genre: "image-gen"
url: "https://huggingface.co/stabilityai/stable-point-aware-3d"
model: "stabilityai/stable-point-aware-3d"
license: "other"
flags: ["unverified"]
risk_notes: "推論時間約0.7秒は投稿者が紹介する研究評価の値で、実機での再現性は未確認。公式READMEの既定VRAM使用量は約10.5GBで、低VRAMモードは約7GB・処理低速化と記載。利用にはHugging Faceでのアクセス申請と認証が必要。"
downloads: 4951
likes: 518
created: "2024-12-28"
updated: "2025-04-08"
type: "model"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/cutetoxicguy/status/2133789364421333060"]
fetched_at: "2026-12-24T10:46:21Z"
---

# SPAR3D (Stable Point-Aware Reconstruction of 3D Objects from Single Images)

## 出来ること

- 単一画像を入力して、テクスチャ付き・UV展開済みの3Dメッシュを生成する画像から3Dへのモデル。点群を中間表現として使い、点群を編集してからメッシュを再生成できる。GLB出力ではテクスチャ解像度を指定でき、三角形または四角形のリメッシュを選べる。四角形メッシュはGLB出力時に三角形へ分割される。

## 目的・背景

- Stable Fast 3Dを基礎とし、点群で条件付けてメッシュの見えない側を制御できるようにする設計。公式リポジトリは点群の編集で背面の詳細を調整できると説明している。推論速度や再構成品質に関する説明は配布元の主張で、ここでは独立実測していない。

## 収録ファイル

- 公式リポジトリには推論スクリプト、Gradioアプリ、ComfyUI用カスタムノードと例のワークフローがある。モデル重みは対象のHugging Faceモデルページで配布される。

## 実行条件

- 公式README記載の要件はPython 3.8以上（PyTorchの版によっては3.9以上）、プラットフォームに合ったPyTorch。CUDAまたはMPSは任意。Gradioアプリとリメッシュには追加のrequirementsファイルが必要。WindowsとMPSは実験的対応とされる。通常時のVRAM使用量は約10.5GB、低VRAMモードは約7GBで処理が遅くなるとREADMEにある。モデルはHugging Faceでアクセス申請し、read権限のトークンでログインして取得する。ライセンスはStability AI Community License。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- CLIはREADME例に従い `python run.py demo_files/examples/fish.png --output-dir output/` を実行。`--texture-resolution` でテクスチャ解像度、`--remesh_option` でNone・Triangle・Quadを指定できる。Gradioは `python gradio_app.py` で起動。点群を編集する場合はGradioエディターでドラッグ・色変更・スケール調整を行い、編集済み点群を再投入してメッシュを作り直す。ComfyUIでは公式リポジトリを `custom_nodes` に配置し依存関係を導入する。

## 変更履歴

- 2026-12-24: 初回登録
