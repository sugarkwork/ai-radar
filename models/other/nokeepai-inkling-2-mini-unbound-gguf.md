---
name: "Inkling-2-Mini-Unbound-GGUF"
genre: "other"
url: "https://huggingface.co/nokeepai/Inkling-2-Mini-Unbound-GGUF"
model: "nokeepai/Inkling-2-Mini-Unbound-GGUF"
license: "apache-2.0"
downloads: 565992
likes: 241
created: "2026-11-21"
updated: "2026-12-26"
flags: ["malicious", "unverified"]
risk_notes: "配布者自身が、元モデルが拒否する有害・危険・違法な依頼にも回答し、安全性の再学習を加えていないと明記している。 配布者は、このモデルが有害・危険・違法な依頼にも詳しく回答すると明記している。利用時は独自の安全対策が必要。掲載された評価値は配布者によるもので、独立検証ではない。"
type: "model"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/mapte_fireball/status/2124284750504640568"]
fetched_at: "2026-12-26T20:17:50+00:00"
---

# Inkling-2-Mini-Unbound-GGUF

## 出来ること

- Inkling 2 MiniをベースにしたGGUFモデルを、llama.cpp、LM Studio、Ollamaなどでローカル実行するための配布ページ。配布者は、元モデルの拒否動作を取り除き、Prime add-onを加えたモデルと説明している。テキストと画像の入力に対応するとの説明があり、画像入力には別途mmprojファイルが必要。

## 目的・背景

- 配布者は、利用者が自分でコンテンツルールを適用する研究者、レッドチーム担当者、創作関係者、開発者向けとしている。安全性の再学習は加えておらず、有害・危険・違法な依頼にも回答し得ると注意を促している。

## 収録ファイル

- 現行版はv3.1。Q8_0、Q6_K、Q5_K_M、Q4_K_M、IQ3_M、IQ2_M、BF16のGGUFが案内されている。配布ページはQ4_K_Mを一般向けの推奨としており、ファイルサイズは17.78 GB。画像入力用にmmproj-Inkling-2-Mini-Q8_0.ggufまたはBF16版が必要。ページには各ファイルのサイズ、必要VRAMの目安、チェックサムも記載されている。

## 実行条件

- ページ記載のllama.cpp手順では、Inkling 2対応とPR #32704のループ修正を含むビルドが必要で、配布者はcommit 19bc41dbbを使用したと記載。Q4_K_Mはファイル自体が17.78 GBで、会話処理にはさらに数GB必要との目安がある。VRAMに収まらない場合は通常RAMへ一部を置けるが、遅くなると説明されている。LM Studio、Ollama等の利用手順も掲載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- llama.cppではモデルと必要に応じてmmprojをダウンロードし、llama-serverに渡して実行する例を掲載。例の設定は`--jinja -c 32768 -ngl 99 --temp 0.6 --top-p 1.0`。配布者はエージェントやコーディング用途にtemperature 0.6、チャットや創作用途に1.0を推奨し、ループが残る場合の対処として思考上限やreasoning_effortの調整を案内している。Ollama用ModelfileとLM Studioでの設定例もある。

## 変更履歴

- 2026-12-26: 初回登録
