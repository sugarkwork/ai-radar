---
name: "Chronicle: A Unified Data, Post-Training, and Evaluation Framework for Real-Time Dual-Brain Voice Agents"
genre: "article"
url: "https://arxiv.org/abs/2612.41890"
published: "2026-12-25"
flags: []
type: "article"
added: "2026-12-29"
first_seen: "2026-12-29"
risk_notes: ""
sources: ["https://x.com/arnaudmercier/status/2138003658927145117"]
fetched_at: "2026-12-29T22:30:27.316898+00:00"
---

# Chronicle: A Unified Data, Post-Training, and Evaluation Framework for Real-Time Dual-Brain Voice Agents

## テーマ

- リアルタイムで会話するフロント側と、非同期で作業するバック側を組み合わせた音声エージェントについて、データ生成、追加学習、評価を扱う論文。WavAgentBenchはコードと一般タスクを含む1,007件の評価ケースで構成される。

## 著者の主張

- 著者らは、ユーザーシミュレーターを用いた対話データ収集と、教師あり追加学習・オンライン強化学習を組み合わせる手法を提案している。追加学習後のモデルは、WavAgentBench上でベースモデルを上回り、先端の非公開リアルタイム音声モデルに匹敵したと報告している。

## 裏取り・注意点

- unverified：性能は著者らのベンチマーク上の報告であり、独立実測や実用・再現性は未確認。公式READMEでは、評価時にフロント側、ハーネス、バック側の組み合わせを区別し、エンドツーエンド評価には環境やプロバイダーの設定が必要としている。READMEは一部のスコアの再現には追加の検証が必要と明記している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 論文：https://arxiv.org/abs/2612.41890
著者が論文から案内する公式リポジトリ：https://github.com/NARUTO-2024/Chronicle

## 変更履歴

- 2026-12-29: 初回登録
