---
name: "SmolVLM2-256M-Video-Instruct"
genre: "other"
url: "https://huggingface.co/HuggingFaceTB/SmolVLM2-256M-Video-Instruct"
model: "HuggingFaceTB/SmolVLM2-256M-Video-Instruct"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "投稿者が挙げた監視映像やゲーム状態のリアルタイム認識について、対象条件での遅延・精度・費用は確認できない。"
downloads: 43083
likes: 283
created: "2025-02-11"
updated: "2026-11-13"
type: "model"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/mingzi206/status/2122894522883453329"]
fetched_at: "2026-12-23T11:27:22Z"
---

# SmolVLM2-256M-Video-Instruct

## 出来ること

- 画像、複数画像、動画とテキストを入力し、説明文や質問への回答をテキストで生成する。画像・動画の生成には対応しない。

## 目的・背景

- 開発元は計算資源が限られる端末でのマルチモーダル推論を用途として挙げる。投稿者は連続スクリーンショットなどへの利用を提案している。

## 収録ファイル

- 公式リポジトリでモデル重み、設定、プロセッサー関連ファイルを提供。モデルカードにはTransformersでの読み込み例がある。

## 実行条件

- 公式例はPython、PyTorch、Transformersを使用。掲載されたCUDA例ではbfloat16とFlashAttention 2を指定する。モデルカードはnum2words、flash-attnを案内している。開発元は動画推論のGPUメモリを1.38 GBと報告しているが、環境ごとの必要量は未確認。

対応言語: モデルカードはNLP言語として英語を記載。日本語の入出力対応は不明。（出典: https://huggingface.co/HuggingFaceTB/SmolVLM2-256M-Video-Instruct）
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- AutoProcessorとAutoModelForImageTextToTextのfrom_pretrainedにモデルIDを渡す。画像または動画と質問をチャット形式にまとめ、プロセッサーで入力テンソルに変換し、generateの出力をデコードする。詳細は公式モデルカードの推論例を参照。

## 変更履歴

- 2026-12-23: 初回登録
