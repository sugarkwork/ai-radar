---
name: "How to Run Muse Glimmer 1.5 30B Uncensored Locally: GGUF, Hardware and Benchmarks"
genre: "article"
url: "https://atomic.chat/blog/guides/how-to-run-muse-glimmer-1-5-30b-uncensored-locally"
published: "2026-12-19"
author: "Alex Shapiro"
flags: []
type: "article"
added: "2026-12-21"
first_seen: "2026-12-21"
risk_notes: ""
sources: ["https://x.com/NFT_Chen/status/2134616790781288472"]
fetched_at: "2026-12-21T00:10:17.344560+00:00"
---

# How to Run Muse Glimmer 1.5 30B Uncensored Locally: GGUF, Hardware and Benchmarks

## テーマ

- Atomic Chatが配布するMuse Glimmer 1.5 30B Uncensoredのローカル実行ガイド。Atomic Chatとllama.cppでの導入、GPUメモリに応じたGGUF選択、LoRAの扱い、画像入力の設定、トラブルシューティングを解説する。Uncensored版はAtomic Chat側の編集版であり、Meta公式版ではない。

## 著者の主張

- 著者は16GB GPUのテキスト利用向けにIQ3_S（12.52GB）、24GB GPUまたは32GB Mac向けにQ4_K_M（16.94GB）を例示する。拒否率試験では標準Q4_K_MにLoRAを強度1.1で適用し、英語Lowで72/81件から0/81件、ロシア語Lowで56/100件から0/100件になったと報告。MMLUは500問で89.8%から90.6%となったが、著者は差が統計的に有意ではないと明記している。単独Q4_K_MのBF16とのTop-1一致率は94.752%と報告されている。

## 裏取り・注意点

- 公式記事とAtomicChatのHugging Face配布ページを確認。記事の手順はAtomic Chatを導入し、推論エンジンを更新、Models Hubで対象GGUFを選択して新規チャットを作成する流れ。8K設定ではFit to device memoryを無効にし、Context Sizeを8.0Kに設定。記事のサンプリング設定はtemperature 1.0、top_p 0.95、top_k 64。llama.cpp利用時は対象GGUFを指定し、Jinjaとコンテキスト設定を使用する。単独Uncensored GGUFにはLoRAを重ねて適用しない。実用性・再現性は未確認。16GBでのIQ3_S適合は著者の容量見積もりで、同ファイルの拒否率は未試験。Atomic Chat v2.7.3でのLoRA強度は1.0で、試験条件の1.1と異なる。拒否判定は回答冒頭のみを検査し、途中の拒否を見逃す可能性がある。元投稿のコーディング・Agent性能指標は原版の値であり、著者は編集版で当該ベンチマークを実施していない。画像入力の単独編集版についても試験結果は未公表。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Atomic Chat、Alex Shapiro、2026-12-19。https://atomic.chat/blog/guides/how-to-run-muse-glimmer-1-5-30b-uncensored-locally
配布元モデルページ https://huggingface.co/AtomicChat/Muse-Glimmer-1.5-30B-Uncensored-GGUF

## 変更履歴

- 2026-12-21: 初回登録
