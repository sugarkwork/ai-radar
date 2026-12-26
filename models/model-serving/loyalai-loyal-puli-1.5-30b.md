---
name: "Loyal Puli 1.5 30B"
genre: "model-serving"
url: "https://huggingface.co/LoyalAI/Loyal-Puli-1.5-30B"
model: "LoyalAI/Loyal-Puli-1.5-30B"
license: "other"
downloads: 1585
likes: 98
created: "2026-12-24"
updated: "2026-12-24"
flags: ["unverified"]
risk_notes: "ベンチマークと速度・メモリ値はモデルカード上の作者報告で、独立した再測定は未確認。ライセンスにはAnthropic製品との自動連携や評価・学習等に関する固有制限がある。"
type: "model"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/twryunosuke/status/2136213966644982199"]
fetched_at: "2026-12-26T22:43:49Z"
---

# Loyal Puli 1.5 30B

## 出来ること

- ローカル環境でテキスト生成を行う30B級モデル。モデルカードでは、思考出力とツール呼び出しに対応し、コンテキスト長は131Kと説明されている。画像入力には対応しない。

## 目的・背景

- MetaのMuse Glimmer 1.5 30Bを基に、重みの大半を三値化したモデル。モデルカードでは、モデル・トークナイザー・チャットテンプレートを合わせたサイズを約6.9 GB（詳細表では6.98 GB）、16-bit版を55.74 GBとしている。

## 収録ファイル

- モデルカード記載の配布にはpacked形式の重み、ローダー、トークナイザー等が含まれ、packed形式のファイルは同梱ローダーで読む形式と説明されている。通常のGGUF配布は別リポジトリに案内されている。

## 実行条件

- モデルカードはApple silicon搭載Mac、CUDA GPU上のpacked実行、または展開後のvLLM利用を案内している。Mac手順はmlx-lmを使用。CUDA手順はPython 3.11以上、PyTorch、safetensors、Triton、Muse Glimmer 1.5対応のTransformersが必要。vLLM用の展開にはダウンロード容量とは別に56 GBの空きディスクが必要とされる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカードのQuick startに従い、`hf download LoyalAI/Loyal-Puli-1.5-30B --local-dir Puli1.5`で取得する。Apple siliconでは`pip install mlx-lm`後に`python Puli1.5/puli_mlx.py '質問文'`を実行する。CUDA向けとvLLM向けの手順・オプションもモデルカードに掲載されている。

## 変更履歴

- 2026-12-26: 初回登録
