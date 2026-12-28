---
name: "Huihui Mistral Large 4 1T A52B Abliterated GGUF"
genre: "other"
url: "https://huggingface.co/huihui-ai/Huihui-Mistral-Large-4-1T-A52B-abliterated-GGUF"
model: "huihui-ai/Huihui-Mistral-Large-4-1T-A52B-abliterated-GGUF"
license: "mit"
downloads: 10916
likes: 32
created: "2026-11-25"
updated: "2026-11-25"
flags: ["unverified"]
risk_notes: "abliterationの有効性や出力傾向は独立検証されていない。配布者は安全性フィルタが大幅に低減され、既定の安全保証がないと説明している。UD-Q2_K_XLは2-bit・約374 GBと表示されるが、必要メモリや実行可否は環境依存で未確認。"
type: "model"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/support_huihui/status/2125482157615571043"]
fetched_at: "2026-12-28T13:47:52.751782+00:00"
---

# Huihui Mistral Large 4 1T A52B Abliterated GGUF

## 出来ること

- 配布者の説明では、ベースモデルをabliterationしたGGUFモデルを利用できる。UD-Q2_K_XLについて、最新のllama.cppを使うコマンド例がモデルカードに掲載されている。

## 目的・背景

- 投稿者は、Transformersに依存せずllama.cppのGGUFモデルだけでabliterationを実施したと説明し、手法の参照先としてllama.cppのcvector-generatorを案内している。cvector-generatorの公式READMEは、GGUFモデルからcontrol vectorを生成する例としてCPU実行、GPU実行、PCA設定、mean方式を記載している。

## 収録ファイル

- モデルカードにUD-Q2_K_XLのGGUFファイル群が掲載されている。カードではこの量子化版を2-bit、約374 GBと表示。カードには別途patch-unsloth-Q3の説明もあるが、投稿で案内されたUD-Q2_K_XLと区別する。

## 実行条件

- モデルカードは最新のllama.cppを指定し、llama-cliでUD-Q2_K_XLの最初の分割ファイルを指定する例を掲載している。例ではコンテキスト長に -c 262144 を指定。実際の必要メモリや実行性能は確認されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカードの例: `llama-cli -m huihui-ai/Huihui-Mistral-Large-4-1T-A52B-abliterated-GGUF/UD-Q2_K_XL/Mistral-Large-4-1T-A52B-UD-Q2_K_XL-00001-of-00009.gguf -c 262144`。モデルカードに記された利用例であり、実機での動作確認ではない。

## 変更履歴

- 2026-12-28: 初回登録
