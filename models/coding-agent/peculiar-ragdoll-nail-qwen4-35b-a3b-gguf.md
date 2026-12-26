---
name: "Nail-Qwen4-35B-A3B-GGUF"
genre: "coding-agent"
url: "https://huggingface.co/peculiar-ragdoll/Nail-Qwen4-35B-A3B-GGUF"
model: "peculiar-ragdoll/Nail-Qwen4-35B-A3B-GGUF"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "性能値は配布者が記載したベンチマーク結果で、独立検証ではない。記載された比較はUD-Q4_K_Mのみで、他の量子化版の性能測定は確認できない。"
downloads: 97079
likes: 55
created: "2026-12-12"
updated: "2026-12-13"
type: "model"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/ai_hakase_/status/2132386404365652412"]
fetched_at: "2026-12-26T19:14:01Z"
---

# Nail-Qwen4-35B-A3B-GGUF

## 出来ること

- Qwen4-35B-A3BのGGUF量子化版を配布するモデル。配布ページによると、各量子化版にSharp Qwen4テンプレート v1.0.0 が埋め込まれ、llama.cppで自動適用される。作者はUD-Q4_K_MでSWE-bench-Live、Claw-Eval、MMLU-Proの比較結果を掲載している。

## 目的・背景

- 作者は、Qwen4の会話テンプレートとプロンプトを調整し、回答の簡潔さやエージェント用途での挙動を改善する目的を説明している。掲載された効果やベンチマーク値は作者の報告であり、独立した評価として確認されたものではない。

## 収録ファイル

- 配布ページにはUD-IQ2_S（25.5 GB）、UD-IQ3_XXS（28.7 GB）、UD-IQ4_XS（32.0 GB）、UD-Q4_K_M（35.2 GB）の選択肢が記載されている。作者は各量子化版が2つのシャードで構成されると説明している。

## 実行条件

- 配布ページはllama.cppでの利用を案内し、UD-Q4_K_Mのベンチマーク環境としてMac Studio M2 Ultraを記載している。量子化版ごとのメモリ目安も掲載されているが、実際の必要量は実行設定や環境に依存する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 配布ページの例: `llama-server -hf peculiar-ragdoll/Nail-Qwen4-35B-A3B-GGUF:UD-Q4_K_M --jinja -c 262144`。タグを変更して量子化版を選ぶ。テンプレートは埋め込み済みで、配布者によればllama.cppが自動適用する。

## 変更履歴

- 2026-12-26: 初回登録
