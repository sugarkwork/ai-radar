---
name: "Unsloth公式 Qwen4 35B-A3B ローカル実行ガイド"
genre: "article"
url: "https://unsloth.ai/docs/models/qwen4"
published: "2026-12-28"
flags: ["unverified"]
risk_notes: "16GBでの実行条件は記事内で2-bit量子化を推奨しており、投稿の「16GでUD-IQ2_S」という説明と概ね一致する一方、必要メモリは記事上でRAM・VRAMまたは統合メモリの合計として示される。ベンチマーク、速度、推論長、メモリ削減の主張はUnslothの測定・説明で、独立実測は確認していない。"
type: "article"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/NFT_Chen/status/2137609544905916906"]
fetched_at: "2026-12-28T23:15:01.644355+00:00"
---

# Unsloth公式 Qwen4 35B-A3B ローカル実行ガイド

## テーマ

- Qwen4-35B-A3Bをローカルで動かすためのUnsloth公式ガイド。GGUF、Unsloth Desktop、llama.cpp、必要メモリ、量子化別の設定を説明する。

## 著者の主張

- UnslothはDynamic v3.5 GGUFについて、他の量子化版より推論長を10〜20%短くしながら高い精度を得たこと、Terminal Bench 4.1などの評価で良好な結果を得たことを報告している。また、EngramをSSDへ移してメモリ使用を30%以上減らすことや、RTX 5090で400+ tok/sをうたっている。これらは同社の説明・評価結果である。

## 裏取り・注意点

- 公式ガイドには、16GB GPUでは2-bit量子化、18GB総メモリでは3-bit量子化と短いコンテキストを試す案、Thinking時のtemperature 1.0・top_p 0.95、非Thinking時のtemperature 0.7・top_p 0.80・presence_penalty 1.5が記載されている。投稿の非Thinking時top_p 0.95はガイドの推奨値と異なる。ガイドはベンチマーク条件としてTerminal Bench 4.1を1M context、Terminal Bench 2.1とDeepSWE v1.1を512Kで実行し、量子化ごとに少なくとも3試行したと述べるが、記載された結果の独立検証は行っていない。実行環境や量子化によって必要メモリ・速度は変わりうる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [Unsloth公式 Qwen4 35B-A3B: How to Run Locally](https://unsloth.ai/docs/models/qwen4)（最終更新 2026-12-28）。同ページにGGUF配布先、導入・実行手順、設定表、Unslothによるベンチマーク説明がある。

## 変更履歴

- 2026-12-28: 初回登録
