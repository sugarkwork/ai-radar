---
name: "Qwen4-35B-A3B-Unbound-Lucid-GGUF"
genre: "coding-agent"
url: "https://huggingface.co/banyohavlusu23/Qwen4-35B-A3B-Unbound-Lucid-GGUF"
model: "banyohavlusu23/Qwen4-35B-A3B-Unbound-Lucid-GGUF"
license: "apache-2.0"
downloads: 9820
likes: 17
created: "2026-12-11"
updated: "2026-12-11"
flags: ["unverified"]
risk_notes: "効果と評価値は配布者が記載した結果であり、独立した再現・実測は未確認。モデルカードにはベースモデルと派生元の情報も記載されている。"
type: "model"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/ai_hakase_/status/2131692040563953881"]
fetched_at: "2026-12-27T10:41:17.629588+00:00"
---

# Qwen4-35B-A3B-Unbound-Lucid-GGUF

## 出来ること

- 作者は、コードベースやツール出力に根拠を置くエージェント型コーディング向けのQwen4-35B-A3B-Unbound派生モデルとして説明している。モデルカードにはGGUF量子化版とLoRAアダプターが掲載され、llama.cpp、vLLM、Ollamaなどでの利用手順がある。

## 目的・背景

- 作者は、指定された対象が存在しないときに近い候補へ置き換えてしまう挙動を抑える目的で調整したと説明している。カード掲載の評価表では、対象欠落時の置換・幻覚率やコーディング課題の結果をベースモデルと比較している。これらは作者掲載の評価で、独立検証は未確認。

## 収録ファイル

- モデルカード記載では、RCO-IQ3_S（29.8 GB）、Q4_K_M（38.5 GB）、Q6_K（54.5 GB）のGGUF量子化版と、別リポジトリで配布する14 MBのLoRAアダプターがある。各量子化版は2 shardと記載。

## 実行条件

- カードにはllama.cppでの実行例があり、GGUFを使うには各量子化版に応じたモデルファイルと実行環境が必要。ツール呼び出しにはllama.cpp起動時の`--jinja`が必要と記載されている。例としてQ4_K_Mは38.5 GB。具体的な最低RAM・VRAM要件はカードに明記されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- llama.cppの場合、カード掲載の例は`llama-server -hf banyohavlusu23/Qwen4-35B-A3B-Unbound-Lucid-GGUF:Q4_K_M --jinja -c 65536 --port 8080`。CLI利用やvLLM、Ollama向けの例もモデルカードに掲載されている。

## 変更履歴

- 2026-12-27: 初回登録
