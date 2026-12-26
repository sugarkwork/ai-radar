---
name: "YuE2-RS-FTW-4.6B v2"
genre: "tts-audio"
url: "https://huggingface.co/goldhub/YuE2-RS-FTW-4.6B_v2"
model: "goldhub/YuE2-RS-FTW-4.6B_v2"
license: "cc-by-nc-sa-4.0"
flags: ["unverified"]
risk_notes: "モデルカードは重みのライセンスを CC BY-NC-SA 4.0 と記載し、個人が生成した楽曲の公開・販売等について別途許可を述べている。利用条件の適用範囲は配布元の LICENSE と基底モデルの規約を確認すること。生成品質の説明や選定理由は配布者の記述で、独立評価ではない。"
downloads: 25608
likes: 38
created: "2026-12-13"
updated: "2026-12-26"
type: "model"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/SlipperyGem/status/2133073789336592683"]
fetched_at: "2026-12-26T04:40:19.980316+00:00"
---

# YuE2-RS-FTW-4.6B v2

## 出来ること

- 入力した歌詞とスタイル指定から楽曲を生成するモデル。配布者は v2 を v1 と同じ 38 層・4.64B パラメータの追加学習版と説明している。

## 目的・背景

- 配布者によると、YuE2-3B を基に学習を続けたモデルで、Ruach Studio 2.2.0 以降の既定モデル。v2 の選定は配布者自身の試聴によるとしている。

## 収録ファイル

- GGUF 量子化版（Q8_0、Q6_K）と BF16 版、PyTorch/Transformers 用ファイル、ComfyUI 用ファイルを掲載。ほかに推論・統合ガイド、論文、デコーダ関連資料などがある。

## 実行条件

- 配布元は Ruach Studio、ComfyUI、コマンドライン等での利用を案内し、GGUF の目安として Q8_0 4.9 GB、Q6_K 3.8 GB、BF16 9.2 GB と記載。具体的な必要VRAMや全環境での互換性はここでは確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカードは Ruach Studio 2.2.0 以降で既定モデルとして利用する方法、ブラウザー上の Hugging Face Space、その他の環境では同梱の INFERENCE.md と INTEGRATION.md を参照する方法を案内している。

## 変更履歴

- 2026-12-26: 初回登録
