---
name: "RecGen3D"
genre: "3d-motion"
url: "https://huggingface.co/zsh523/RecGen3D"
model: "zsh523/RecGen3D"
license: "other"
flags: ["unverified"]
risk_notes: "単一のライセンスは設定されていません。公式READMEは複数の上流プロジェクトの利用条件、とくに非商用研究向けの制限があると説明しています。利用前にLICENSES内の各契約を確認してください。"
downloads: 0
likes: 2
created: "2026-09-18"
updated: "2026-09-19"
type: "model"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/cutetoxicguy/status/2131992519466447248"]
fetched_at: "2026-12-27T03:49:32Z"
---

# RecGen3D

## 出来ること

- 背景を除去した1物体の画像2〜8枚から三角形メッシュを生成する。出力はPLYまたはGLBにでき、生成を条件付けた4096点のcanonical point cloudも保存する。

## 目的・背景

- 作者の説明では、複数視点の再構成で得たcanonical geometric anchorsを3D diffusion generatorに渡し、形状の幾何情報を手がかりに補完・生成する構成。機能や品質に関する説明は配布者による記述であり、独立した実機評価ではない。

## 収録ファイル

- 配布ページにはStage 1用のcanonical VGGT重み（約3.9 GB）と、Hunyuan3D-Omni向けLoRAおよびconditioning point encoderの重み（約157 MB）がある。これらだけでは全モデルを構成せず、VGGT-1BとHunyuan3D-Omniの上流チェックポイントも必要。公式リポジトリにはコードと27個の例があり、例画像は別のHugging Faceデータセットから取得する手順。

## 実行条件

- 公式READMEで確認できる検証済み構成はPython 3.10、CUDA 12.1、PyTorch 2.5.1、RTX 4090（24 GB）1枚。重み一式は約23 GB。RTX 4090で1物体あたり約30秒・GPUメモリ19 GBという値は配布ページの記述で、独立実測ではない。ライセンスは単一条件ではなく、上流コンポーネントを含む各契約の確認が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式READMEの手順は、リポジトリを取得して`bash install.sh`を実行し、`recgen3d`環境を有効化、`bash scripts/download_weights.sh`で重みを用意してから、背景除去済みの単一物体RGBA PNG 2〜8枚を`python inference.py --ckpt pretrained_weights/recgen3d/recgen3d.safetensors --images path/to/view_*.png --name my_object --output outputs/`に渡す。通常写真は`python scripts/preprocess_images.py`で前処理する手順も記載。実行コマンドは掲載者の文書に基づくもので、この候補の環境での動作確認は行っていない。

## 変更履歴

- 2026-12-27: 初回登録
