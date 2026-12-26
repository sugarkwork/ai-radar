---
name: "Gemma 4の構造を活かした小型翻訳モデル開発：Logit蒸留からCPO、非対称量子化まで"
genre: "article"
url: "https://zenn.dev/knowledgework/articles/2f951461067ff2"
published: "2026-12-24"
flags: ["unverified"]
risk_notes: "記事内の性能・速度・メモリ使用量などの数値は著者の報告。評価条件や再現性を独立に確認していないため、未検証として扱う。"
type: "article"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/twryunosuke/status/2136084224964751720"]
fetched_at: "2026-12-26T22:25:40.945754+00:00"
---

# Gemma 4の構造を活かした小型翻訳モデル開発：Logit蒸留からCPO、非対称量子化まで

## テーマ

- Gemma 4 E2B/E4Bを用いた小型翻訳モデルの開発。記事では、同一トークナイザを利用したLogit蒸留、モデル自身の誤答を使うOn-Policy CPO、Transformer本体とPLEに別の量子化形式を割り当てる方法を紹介している。

## 著者の主張

- 著者は、Gemma 4のPLE構造や共有語彙を踏まえた学習・量子化により、メモリ使用量や翻訳品質、文体制御を改善できたと報告している。例として、教師モデルのTop-16対数確率をCE損失と併用する蒸留、Greedy誤答をrejected例にする選好最適化、llama-quantizeの--tensor-typeでper_layer_token_embd.weightにq4_0を指定する手順を掲載。これらの効果と数値は著者の実験報告である。

## 裏取り・注意点

- 記事本文に具体的な設計やコマンド例があり、ナレッジ記事として登録。記事に記載された評価結果は独立検証していない。実用性や再現性は未確認（unverified）。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- https://zenn.dev/knowledgework/articles/2f951461067ff2

## 変更履歴

- 2026-12-26: 初回登録
