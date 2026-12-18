---
name: "Qwen2.5-3B-Instruct-abliterated-GGUF"
genre: "other"
url: "https://huggingface.co/mradermacher/Qwen2.5-3B-Instruct-abliterated-GGUF"
model: "mradermacher/Qwen2.5-3B-Instruct-abliterated-GGUF"
license: "apache-2.0"
downloads: 38428
likes: 31
created: "2024-11-04"
updated: "2026-10-20"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 本文に記載した事項。"
type: "model"
added: "2026-12-18"
first_seen: "2026-12-18"
sources: ["https://x.com/mingzi206/status/2121904165316411840"]
fetched_at: "2026-12-18T13:24:38Z"
---

# Qwen2.5-3B-Instruct-abliterated-GGUF

## 出来ること

- 配布者のモデルカードによると、huihui-ai/Qwen2.5-3B-Instruct-abliteratedを元にした静的量子化GGUFモデル。Q2_KからQ8_0、F16まで複数の量子化形式が掲載されている。投稿者は「无甲（無制限）」モデルとして紹介しているが、この性質は投稿者の説明であり、独立に確認したものではない。

## 目的・背景

- 投稿者はiOS版PocketPal AI、AndroidのソースコードとAPK、そしてこのGGUF重みを同じ投稿で案内している。本候補は投稿のリンク先であるモデル配布物を対象とする。

## 収録ファイル

- モデルカードの量子化一覧にはQ2_K、Q3_K_S/M/L、IQ4_XS、Q4_K_S/M、Q5_K_S/M、Q6_K、F16、Q8_0がある。配布者の一覧ではQ4_K_S/Mをfast, recommended、Q8_0をfast, best qualityと説明している。カードは一部の量子化を分割ファイルとして示す。

## 実行条件

- GGUF対応ランタイムが必要。配布カードにはllama.cppでmacOS/LinuxにインストールしてQ4_K_Mを起動する例が掲載されている。必要メモリ等の実機条件は確認していない。

対応言語: 元のQwen2.5公式モデルカードは29以上の言語を挙げ、日本語を含める。対象のabliterated GGUF自体の言語別性能は確認できない。（出典: https://huggingface.co/Qwen/Qwen2.5-3B-Instruct）
日本語対応: 元のQwen2.5ファミリーの公式説明では日本語を含む29以上の言語をサポート。abliterated派生モデルでの日本語性能・品質は未確認。（出典: https://huggingface.co/Qwen/Qwen2.5-3B-Instruct）

## 使い方

- 配布カード記載の例: `curl -LsSf https://llama.app/install.sh | sh` でインストールし、`llama cli -hf mradermacher/Qwen2.5-3B-Instruct-abliterated-GGUF:Q4_K_M` でターミナルから実行する。これは配布者の手順であり、こちらでは実行していない。

## 変更履歴

- 2026-12-18: 初回登録
