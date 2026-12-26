---
name: "Swift-Qwen4-35B-A3B-Uncensored-Heretic-GGUF"
genre: "other"
url: "https://huggingface.co/OS-Software/Swift-Qwen4-35B-A3B-Uncensored-Heretic-GGUF"
model: "OS-Software/Swift-Qwen4-35B-A3B-Uncensored-Heretic-GGUF"
license: "apache-2.0"
downloads: 497304
likes: 64
created: "2026-12-12"
updated: "2026-12-12"
flags: []
type: "model"
added: "2026-12-26"
first_seen: "2026-12-26"
risk_notes: ""
sources: ["https://x.com/aiaicreate/status/2132271549264920672"]
fetched_at: "2026-12-26T20:57:58Z"
---

# Swift-Qwen4-35B-A3B-Uncensored-Heretic-GGUF

## 出来ること

- GGUF形式のQwen4派生モデルを使ったテキスト生成。配布者は安全性調整を大幅に低減したモデルと説明しており、通常より有害・不正確・偏った出力が増える可能性を記載している。

## 目的・背景

- 配布者によると、ukisai/Swift-Qwen4-35B-A3BをベースにQwen4 v3 Heretic pipelineで編集・量子化した派生モデル。変更したテンソルや評価内容はモデルカードに記載されている。

## 収録ファイル

- UD-Q8_K_XL、UD-Q5_K_XL、UD-Q4_K_XL、UD-IQ4_XS、UD-Q3_K_XL、UD-Q2_K_XL、GSQ-RCO系4形式のGGUFとLoRAを掲載。モデルカードの表ではUD-Q4_K_XL本体が24.72 GB、対応するn-gram tableが11.52 GB。分割GGUFは`-00001-of-00002.gguf`を指定して起動する。

## 実行条件

- Qwen4対応のllama.cpp（モデルカード記載の対応コミット以降）が必要。モデルカードにはUD-Q4_K_XLを使うllama-serverの起動例がある。ファイルサイズは量子化形式ごとに異なり、GPU・メモリ要件の一律な数値は確認できない。

対応言語: モデルカードのタグに英語・日本語と表示。具体的な対応範囲・条件の詳細は明記なし。（出典: https://huggingface.co/OS-Software/Swift-Qwen4-35B-A3B-Uncensored-Heretic-GGUF）
日本語対応: 日本語タグがあり、日本語を含む評価用データへの言及もある。日本語全般の性能保証ではない。（出典: https://huggingface.co/OS-Software/Swift-Qwen4-35B-A3B-Uncensored-Heretic-GGUF）

## 使い方

- モデルカードの例では、llama-serverに分割ファイルの`-00001-of-00002.gguf`を指定し、`-ngl 99 -fa on -c 32768 --jinja`とサンプリング設定を付けて起動する。推測デコード、thinking無効化、画像入力用mmproj、GPUメモリが少ない場合の`--n-cpu-moe N`についても同ページに設定例がある。

## 変更履歴

- 2026-12-26: 初回登録
