---
name: "TensorFold Hy4-flash MLX 4-bit with DFly2"
genre: "model-serving"
url: "https://huggingface.co/TensorFold/Hy4-flash-MLX-4bit-MTP"
model: "TensorFold/Hy4-flash-MLX-4bit-MTP"
license: "other"
downloads: 983
likes: 5
created: "2026-11-18"
updated: "2026-11-18"
flags: ["unverified"]
risk_notes: "モデルカードにはmlx-vlmのロード例とmlx-lmサーバー手順が掲載されている一方、TensorFold 1.2.9は起動時にこのアーキテクチャを拒否すると記載。生成、DFly2有効時の動作・同等性、実行時メモリ要件は未検証。重みファイルは129.86 GB。"
type: "model"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/ashxhart/status/2123046070582157458"]
fetched_at: "2026-12-24T05:06:39Z"
---

# TensorFold Hy4-flash MLX 4-bit with DFly2

## 出来ること

- Tencent Hy4-flashをMLX affine 4-bit safetensors形式に変換したモデル配布物。テキストと画像を入力するマルチモーダルモデルとして説明されている。DFly2ドラフターと設定を含む。

## 目的・背景

- Apple Siliconで利用するためのTensorFoldによるMLX変換。モデルカードはプレビュー版とし、変換検査は通過した一方、TensorFold 1.2.9で起動時にアーキテクチャが拒否され、生成およびDFly2との同等性は未検証と説明している。

## 収録ファイル

- MLX affine 4-bitのターゲット重み（129.86 GB）。大半の重みは量子化グループサイズ64、Engram埋め込みは32。DFly2ドラフターの重み・設定は元精度で、ビジョンタワーとMoEルーターゲートも元精度。トークナイザー、プロセッサ、チャットテンプレート、DFly2設定を保持したと配布者が記載。

## 実行条件

- MLX対応のApple Silicon向け配布としてタグ付けされている。実行時メモリ量はエンジン、コンテキスト長、キャッシュ設定、同時リクエスト数に依存し、必要量は未検証。モデルカードにはTensorFold 1.2.9が起動時に拒否するとある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカードにはmlx-vlmでload、load_config、apply_chat_template、generateを呼ぶPython例と、mlx-lmをインストールして mlx_lm.server --model "TensorFold/Hy4-flash-MLX-4bit-MTP" でローカルサーバーを起動する例がある。Pi、Hermes Agent、OpenClawから接続する設定例も掲載。記載された例の実行成功は確認されていない。

## 変更履歴

- 2026-12-24: 初回登録
