---
name: "ReplayKV: Bounded-Replay Long-Context Serving with a Self-Built Index"
genre: "model-serving"
url: "https://arxiv.org/abs/2612.35550"
published: "2026-06-10"
flags: []
type: "article"
added: "2026-12-23"
first_seen: "2026-12-23"
risk_notes: ""
sources: ["https://x.com/arnaudmercier/status/2135709710212804851"]
fetched_at: "2026-12-23T12:16:58.956330+00:00"
---

# ReplayKV: Bounded-Replay Long-Context Serving with a Self-Built Index

## テーマ

- 長文入力をCPUで索引化し、質問に必要な範囲だけをモデルに渡す推論配信方式。論文は語彙統計と事前生成した意味タグを使う索引、質問時の選択処理、vLLMプラグインおよびローカル推論向けプロキシへの統合を説明する。

## 著者の主張

- 著者は64トークン単位の索引と2.4 MBの意味タグ表を用い、質問ごとに数千トークン以下の作業集合を選択する方式を提案する。RULERの128K条件でQwen2.5-7Bは95.38、14Bは98.46、32Bは100.0と報告。1M〜8Mでは単一A100上で95.0〜100.0、GPUメモリ33.4 GB一定と報告している。

## 裏取り・注意点

- arXiv本文で設計と評価条件を確認。著者の評価は各タスク5サンプルで、証拠を局所的に抽出できる用途を対象とする。全文を必要とする推論への一般化は主張されていない。CPU索引化のコストは入力長に応じて増える。独立実測・実用性・再現性は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Kareem Fareed, arXiv v1。本文 https://arxiv.org/html/2612.35550v1 。論文がリンクする実装 https://github.com/KookiesNKareem/replaykv 。

## 変更履歴

- 2026-12-23: 初回登録
