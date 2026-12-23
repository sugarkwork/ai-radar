---
name: "Minico M2 (1.7B)"
genre: "model-serving"
url: "https://huggingface.co/Mincofficial/Minico-M2-1.7B"
model: "Mincofficial/Minico-M2-1.7B"
license: "other"
flags: ["unverified"]
risk_notes: "投稿の約99 tokens/s、594 MBという数値は対象モデルカードでは確認できない。作者の速度報告は別のMLX版カードに記載され、対象版への直接適用はできない。日本語対応は不明。商用利用には売上高による制限がある。"
downloads: 1126
likes: 26
created: "2026-12-09"
updated: "2026-12-13"
type: "model"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/RoundtableSpace/status/2133951674012115093"]
fetched_at: "2026-12-23T09:49:45Z"
---

# Minico M2 (1.7B)

## 出来ること

- 文章生成時の推論量を low、high、max の3段階で指定できる。作者は数学、コード、指示追従などの評価結果を公開している。最終評価にツール利用と複数段階のエージェント課題は含まれない。

## 目的・背景

- Liquid AI の LFM3-1.7B を追加学習した小型推論モデル。作者の8ベンチマーク評価では平均75.4対73.4だったが、差の95%信頼区間はゼロを含む。独立した性能検証は未実施。

## 収録ファイル

- 公式カードは Safetensors の重み、トークナイザー、チャットテンプレートを案内している。GGUF は Q6_K、Q4_K_M、Q8_0、F16、MLX は4-bit、8-bit、bf16の配布を案内している。各形式の実行条件は異なる。

## 実行条件

- 作者は Python 3.12、transformers 5.27.1、torch 2.15.0 での利用を報告している。MLX は Apple Silicon 向け。GGUF は llama.cpp を使用する。年商1000万米ドル以上の企業の商用利用には制限がある。再配布時は LICENSE と MODIFICATIONS.md の通知を含める。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- Transformers と torch を導入し、公式モデルIDでモデルを読み込む。GGUF の llama-server では作者は -c 32768 と --no-reasoning-preserve を案内している。リクエストの chat_template_kwargs に reasoning_effort を low、high、max のいずれかで指定する。省略時は high。

## 変更履歴

- 2026-12-23: 初回登録
