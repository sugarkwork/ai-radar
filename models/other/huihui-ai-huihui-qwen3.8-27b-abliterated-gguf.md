---
name: "Huihui-Qwen3.8-27B-abliterated-GGUF"
genre: "other"
url: "https://huggingface.co/huihui-ai/Huihui-Qwen3.8-27B-abliterated-GGUF"
model: "huihui-ai/Huihui-Qwen3.8-27B-abliterated-GGUF"
license: "apache-2.0"
downloads: 5167999
likes: 2883
created: "2026-08-16"
updated: "2026-11-15"
flags: ["unverified"]
risk_notes: "一部の派生系列は一部レイヤーのみをablatedした試験・検証用で、対応する実行環境も異なる。選ぶファイルの説明を確認すること。独立した性能評価・実機動作確認は未実施。"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/support_huihui/status/2121423909832847513"]
fetched_at: "2026-12-15T07:03:16Z"
---

# Huihui-Qwen3.8-27B-abliterated-GGUF

## 出来ること

- Qwen/Qwen3.8-27Bをベースに配布者がabliterationを適用したGGUFモデル。モデルカードは画像・テキスト入力のタスク情報を掲載し、安全フィルタリングが低減されたモデルとして説明している。これは配布者の説明であり、効果を独立検証した結果ではない。

## 目的・背景

- 配布者は、TransformerLensを使わずにLLMの拒否応答を減らす粗いproof-of-conceptとして作成したと説明している。

## 収録ファイル

- BF16および複数の量子化ファイルを配布。カードにはQ2_K、Q4_K、Q6_K、Q8_0などが掲載されており、ファイルごとに容量が異なる。一部の派生系列は一部レイヤーのみをablatedした試験・検証用として説明されている。Ternary系列はPrismML-Eng/llama.cpp forkのカーネルを必要とし、通常版llama.cppでは動作しないとの記載がある。

## 実行条件

- モデルカードの例ではllama.cppを使い、コンテキスト長262144を指定する通常例と、2×RTX 6000 Pro構成で1M contextを指定するBF16例を掲載。必要資源・互換性は選ぶ量子化ファイルと実行環境に依存する。Ternary系列には専用forkが必要との記載がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカード掲載のllama.cpp例: `llama-cli -m huihui-ai/Huihui-Qwen3.8-27B-abliterated-GGUF/Huihui-Qwen3.8-27B-abliterated-Q4_K.gguf -c 262144`。掲載手順であり、この環境での実行は確認していない。

## 変更履歴

- 2026-12-15: 初回登録
