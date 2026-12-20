---
name: "llama.cppのQ2_0向けAVX-VNNI最適化に関する報告"
genre: "article"
url: "https://reddit.com/r/LocalLLaMA/comments/1xx0fqn/cpuonly_boost_for_q2_0_on_avxvnni_pull_request"
published: "2026-11-15"
flags: []
type: "article"
added: "2026-12-20"
first_seen: "2026-12-20"
risk_notes: ""
sources: ["https://x.com/ai_hakase_/status/2122164262650908876"]
fetched_at: "2026-12-20T15:34:50.607386+00:00"
---

# llama.cppのQ2_0向けAVX-VNNI最適化に関する報告

## テーマ

- llama.cppのQ2_0 CPUカーネルに関するAVX-VNNI最適化と、AVX2実装との性能比較。

## 著者の主張

- 投稿者は、AMD EPYC 9645の8コア・RAM 16GBで通常ウォームアップ後に3回測定したと説明し、Bonsaiモデルの複数サイズでVNNI + VBMIとupstream masterのtok/sを比較している。投稿者の表ではprompt processingはおおむね1.30～1.33倍、decodeはモデルにより0.97～1.22倍。別のQ2_0 MoE構成についても、AVX2経路と以前のAVX-VNNIカーネルの測定値を掲載している。これらは投稿およびリンク先PRの報告値であり、一般的な性能保証ではない。

## 裏取り・注意点

- 投稿本文と掲載日をRedditの投稿データで確認。リンク先の公式llama.cpp PR #26348はQ2_0向けx86 VNNI実装を説明し、PR作者のベンチマーク条件と結果も掲載している。記事の測定値は投稿者・PR作者の報告として記載し、今回独立に再測定していない。記事は実行手順を示すものではなく、測定結果と関連PRの紹介が中心。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Reddit記事本文と公開日時、および関連PR #26348、AVX-512 VNNI関連PR #32307を参照。

## 変更履歴

- 2026-12-20: 初回登録
