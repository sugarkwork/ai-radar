---
name: "Moodist: GPU Collectives as CPU-Driven Compiled Plans"
genre: "article"
url: "https://arxiv.org/abs/2612.45769"
published: "2026-12-29"
flags: ["unverified"]
risk_notes: "性能値は論文著者による報告であり、独立した再現・検証は未確認。"
type: "article"
added: "2026-12-30"
first_seen: "2026-12-30"
sources: ["https://x.com/arnaudmercier/status/2138332702038241590"]
fetched_at: "2026-12-30T21:24:48.418404+00:00"
---

# Moodist: GPU Collectives as CPU-Driven Compiled Plans

## テーマ

- 大規模GPUクラスタでの分散学習におけるcollective通信ライブラリ「moodist」の設計と評価を扱う論文。

## 著者の主張

- 論文は、ゼロコピーのCPU駆動オーケストレーション、railに沿った階層型collective、コンパイル済みプランと実行時カーネル生成、コルーチンを使う軽量ランタイムを提案する。著者はGB300でNCCLの各設定における最速モード比の幾何平均速度向上1.44～1.98倍、最大4.98倍、および671Bパラメータモデルの転送を0.5秒で行いPyTorch DTensor比32倍と報告している。これらは論文中の著者報告値。

## 裏取り・注意点

- arXivの論文ページでタイトル、著者、提出日、要旨に記載された設計と性能主張を確認。性能値の独立再現や実環境での有効性は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文ページ：https://arxiv.org/abs/2612.45769

## 変更履歴

- 2026-12-30: 初回登録
