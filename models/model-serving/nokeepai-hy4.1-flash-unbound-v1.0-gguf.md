---
name: "Hy4.1-flash-Unbound-v1.0-GGUF"
genre: "model-serving"
url: "https://huggingface.co/nokeepai/Hy4.1-flash-Unbound-v1.0-GGUF"
model: "nokeepai/Hy4.1-flash-Unbound-v1.0-GGUF"
license: "other"
downloads: 9076
likes: 5
created: "2026-12-24"
updated: "2026-12-24"
flags: ["unverified"]
risk_notes: "配布者はNKQ量子化の誤差やperplexity改善を報告していますが、独立した再測定ではありません。配布者は安全レイヤーが再適用されていないモデルと説明し、エンドユーザー向けに公開する場合は独自のモデレーションが必要と記載しています。"
type: "model"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/ai_hakase_/status/2136448805935472783"]
fetched_at: "2026-12-25T21:29:28Z"
---

# Hy4.1-flash-Unbound-v1.0-GGUF

## 出来ること

- 配布ページでは、Tencent Hy4.1-flash由来のUnboundモデルをGGUF形式で提供。NKQ-Q6_K、NKQ-Q4_K_M、NKQ-IQ4_XS、NKQ-Q3_K_Mなどの量子化版に加え、Q8_0やIQ2_M、Vision projector、分割Engramファイルが案内されています。

## 目的・背景

- 配布者は、元モデルが拒否するセンシティブな依頼に直接回答するモデルとして説明しています。安全レイヤーは再適用されていないとの注意があります。

## 収録ファイル

- 配布ページにGGUF量子化版、Vision projector（mmproj）、分割Engram GGUFが掲載されています。量子化ごとにファイルサイズと構成が異なります。

## 実行条件

- 配布ページのQuick Startはllama.cpp b13681以降を要求し、b13689でテストしたと記載しています。NKQ-Q4_K_Mの例では32,768 contextを設定し、Engramファイルとmmprojを指定しています。必要メモリは量子化と実行構成に依存し、ページにはGGUF本体約52〜154 GiBに加えてEngram約33.2 GiBという目安があります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 配布ページの例ではllama-serverにモデルの分割GGUFを指定し、Engramを--pleで、Vision projectorを--mmprojで指定して起動します。テキストのみで使う場合はmmprojを省略可能と記載されています。

## 変更履歴

- 2026-12-25: 初回登録
