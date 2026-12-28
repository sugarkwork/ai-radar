---
name: "Looped Qwen3.8-27B: Retrofitting Recurrent Depth onto a Frozen Open Model"
genre: "article"
url: "https://blog.tiltastech.com/projects/looped-qwen38-recurrent-depth/"
published: "2026-11-27"
flags: ["unverified"]
risk_notes: "記事記載のベンチマーク結果・速度・メモリ値は著者による評価報告で、独立再現は未確認。数値は記事中で評価条件や対象セットが異なるため、比較時は各条件を参照。"
type: "article"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/NFT_Chen/status/2130581975488729136"]
fetched_at: "2026-12-28T20:27:00.150198+00:00"
---

# Looped Qwen3.8-27B: Retrofitting Recurrent Depth onto a Frozen Open Model

## テーマ

- 凍結したQwen3.8-27Bの中間層を複数回通すループアダプターとLoopCDを後付けする方法。記事には構成説明、導入手順、評価結果、低ビット量子化時の評価、注意点がまとめられている。

## 著者の主張

- 著者は、MacとCUDA/vLLM向けの導入方法を示し、LiveCodeBench v6、AIMEなどで精度や生成トークン数が改善したと報告している。記事では、Apple Silicon向けに24 GB以上のRAM、CUDA向けにGPUメモリ別の基盤モデル選択例を記載。改善幅や性能上の位置づけは著者による報告である。

## 裏取り・注意点

- 記事自体に具体的な導入コマンド、設定、評価条件と結果があるため、手順・調査資料として採用。ベンチマークや実行性能の独立再現は未確認。記事には複数の更新版と評価設定が併記されているため、数値を読む際はバージョン、評価セット、トークン上限、量子化条件を確認する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [作者本人の記事](https://blog.tiltastech.com/projects/looped-qwen38-recurrent-depth/)

## 変更履歴

- 2026-12-28: 初回登録
