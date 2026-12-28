---
name: "Gemini 4 Neonを使ったQwen4-35B-A3Bのローカル推論速度報告"
genre: "article"
url: "https://x.com/SuzukuStudio/status/2130904866734371182"
published: "2026-12-10"
flags: ["unverified"]
risk_notes: "Prefill 1000 tok/s、最大Decode 45 tok/sは投稿者の報告で、独立した実測ではない。投稿者は日本語Decodeでは31 tok/s程度、一部Hydrogenフォールバックが発生すると補足している。独自エンジンのソースや再現手順は確認できず、他環境での実用性・再現性は未確認。元投稿の日付は投稿者本人のXページではなく、同投稿を転載したページで確認。"
type: "article"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/SuzukuStudio/status/2130904866734371182"]
fetched_at: "2026-12-28T04:34:45.391827+00:00"
---

# Gemini 4 Neonを使ったQwen4-35B-A3Bのローカル推論速度報告

## テーマ

- Gemini 4 NeonとQwen4-35B-A3Bに関するローカル推論速度の投稿者報告。

## 著者の主張

- 投稿者はCore Ultra 9 288V、内蔵GPUのIntel Arc 140VでUD-IQ4_NLを動かし、Prefill 1000 tok/s、最大Decode 45 tok/sを達成したと述べる。補足投稿では、独自のFlash-Next向けROCmエンジンを改造したこと、一部でHydrogenへのフォールバックが起きること、日本語Decodeなどでは約31 tok/sになることを説明している。投稿者の説明によると、Gemini 4 NeonはローカルLLMのWorkerとしてではなく、ローカルPCに接続してコーディングするために使った。

## 裏取り・注意点

- 投稿本文と補足は投稿者自身の報告として確認できるが、ベンチマーク条件の全容、エンジンのソース、第三者による再測定は確認できない。記載された速度や「実用的な速度」という評価は投稿者の主張であり、独立検証済みの結果ではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 元投稿: https://x.com/SuzukuStudio/status/2130904866734371182
投稿本文・補足投稿の表示と日付確認に使った転載ページ: https://xitter.gq/SuzukuStudio/status/2130904866734371182

## 変更履歴

- 2026-12-28: 初回登録
