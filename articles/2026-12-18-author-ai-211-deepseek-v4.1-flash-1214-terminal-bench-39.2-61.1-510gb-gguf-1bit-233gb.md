---
name: "生成AI研究室(211) DeepSeek-V4.1-Flash-1214——Terminal-Bench 39.2→61.1、並列ツール呼び出し、本体510GB・GGUF 1bitは233GB"
genre: "eval"
url: "https://make-profit.net/2026/12/16/genai-lab-211-deepseek-v4-1-flash-1214-dec-14-mit-510gb-fp8-40-layers-384-experts-6-active-1m-context-terminal-bench-4-1-39-2-to-61-1-parallel-tool-calls-gguf-1-bit-233gb-unsloth-claims-64gb-ram-with/"
published: "2026-12-18"
flags: ["unverified"]
risk_notes: "64GB RAMでの実行要件とGGUFの容量はUnsloth側の配布ページに記載された内容で、記事の独立測定ではない。記事本文には後日の実行記録への追記があるが、この記事自体の記述と分けて読む必要がある。"
type: "article"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/Phantom_202601/status/2132952730906017895"]
fetched_at: "2026-12-26T07:33:52.786399+00:00"
---

# 生成AI研究室(211) DeepSeek-V4.1-Flash-1214——Terminal-Bench 39.2→61.1、並列ツール呼び出し、本体510GB・GGUF 1bitは233GB

## テーマ

- DeepSeek-V4.1-Flash-1214の公式ベンチマークとモデル設定、配布されているGGUF量子化版の容量・実行要件を整理した記事。

## 著者の主張

- 記事は、Terminal-Bench 4.1が1017版の39.2から1214版の61.1に上がったこと、並列ツール呼び出しでタスク完了時間を短縮するという説明、FP8本体約510GBとGGUF 1bit版約233GBを紹介している。64GB RAMでの実行はUnslothの案内として扱い、記事公開時点で著者の環境では速度未確認としている。

## 裏取り・注意点

- DeepSeekの公式モデルカードにもTerminal-Bench 4.1の61.1対39.2、並列ツール呼び出しによる往復・待ち時間の削減、推奨設定が記載されている。評価値は公式記載であり、独立した再測定を意味しない。Unslothの配布ページにはGGUF向けの実行案内がある。記事記載の容量・RAM条件は配布者側の情報として読む。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事: https://make-profit.net/2026/12/16/genai-lab-211-deepseek-v4-1-flash-1214-dec-14-mit-510gb-fp8-40-layers-384-experts-6-active-1m-context-terminal-bench-4-1-39-2-to-61-1-parallel-tool-calls-gguf-1-bit-233gb-unsloth-claims-64gb-ram-with/
公式モデルカード: https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214
Unsloth GGUF配布ページ: https://huggingface.co/unsloth/DeepSeek-V4.1-Flash-1214-GGUF

## 変更履歴

- 2026-12-26: 初回登録
