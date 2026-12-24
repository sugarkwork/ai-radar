---
name: "Hy4 Flash MLX 8-bit MTP"
genre: "model-serving"
url: "https://huggingface.co/TensorFold/Hy4-flash-MLX-8bit-MTP"
license: "other"
flags: ["unverified"]
risk_notes: "配布者のモデルカードによると、TensorFold 1.2.9はこのアーキテクチャを起動時に拒否し、生成、DFly2との出力整合性、実行時メモリ要件は未検証。重みの変換チェック通過は記載されているが、この版での推論動作は確認されていない。保存時の重みサイズは239.30 GB。"
model: "TensorFold/Hy4-flash-MLX-8bit-MTP"
downloads: 718
likes: 4
created: "2026-11-18"
updated: "2026-11-18"
type: "model"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/ashxhart/status/2123046070582157458"]
fetched_at: "2026-12-24T05:06:23.277233+00:00"
---

# Hy4 Flash MLX 8-bit MTP

## 出来ること

- TensorFoldによるHy4 FlashのMLX affine 8-bit変換モデル。配布者の説明では、TencentのDFly2 drafterを元の精度で同梱し、テキストと画像を入力するマルチモーダルモデルとして構成されている。

## 目的・背景

- TencentのHy4 Flash重みをApple Silicon向けMLX形式で利用するための変換配布。MTP版にはDFly2 drafterが含まれる。

## 収録ファイル

- 配布者の記載では、MLX affine 8-bit safetensors、量子化グループサイズ64（大部分の重み）および32（Engram埋め込み）、元精度のDFly2重みと設定、元精度のvision towerおよびMoE router gatesを収録。保存時の重みファイル合計は239.30 GB。

## 実行条件

- 配布ページはApple Silicon向けのMLX配布として案内している。モデルの利用例にはmlx-vlmが示される一方、ローカルサーバー例はmlx-lmを使用。TensorFold 1.2.9では起動時にこのアーキテクチャが拒否されると配布者が記載しており、動作するランタイム版、必要メモリ、生成対応は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 配布ページのmlx-vlm例では、mlx-vlmをインストールし、mlx_vlm.load("TensorFold/Hy4-flash-MLX-8bit-MTP")でモデルとprocessorを読み込み、apply_chat_templateで入力を整形してgenerateを呼ぶ手順が掲載されている。ページ自身が生成の実行確認は未完了としているため、手順は配布者の掲載内容であり再現性は未確認。

## 変更履歴

- 2026-12-24: 初回登録
