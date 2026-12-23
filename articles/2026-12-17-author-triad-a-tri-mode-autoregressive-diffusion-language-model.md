---
name: "TriAD: A Tri-Mode Autoregressive-Diffusion Language Model"
genre: "article"
url: "https://arxiv.org/abs/2612.29567"
published: "2026-12-17"
flags: ["unverified"]
risk_notes: "高速化は単一H200・バッチサイズ1でのデコード区間の著者報告。独立実測と実用環境での再現性は未確認（unverified）。"
type: "article"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/arnaudmercier/status/2135707151637037403"]
fetched_at: "2026-12-23T12:28:05.487199+00:00"
---

# TriAD: A Tri-Mode Autoregressive-Diffusion Language Model

## テーマ

- 凍結した自己回帰モデルに切り替え可能な低ランクアダプターと専用の正規化パラメーターを追加し、3種類の生成方式を扱う研究。

## 著者の主張

- 浅い拡散経路で下書きを並列生成し、元の自己回帰モデルで検証する。層とFFNのスキップ、既存のKVキャッシュの再利用を組み合わせる。Qwen3-8Bを用いた評価で、7ベンチマークの平均デコード高速化率は5.47倍と報告している。

## 裏取り・注意点

- arXivの要旨で方式と評価条件を確認。高速化率はgreedy ARとの比較で、単一NVIDIA H200・バッチサイズ1に限定される。独立した再現性検証は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- https://arxiv.org/abs/2612.29567 — Yong Liuほか。初回投稿2026-12-17、v2改訂2026-12-22。

## 変更履歴

- 2026-12-23: 初回登録
