---
name: "Studying Swarm Architectures"
genre: "article"
url: "https://www.letta.com/blog/studying-swarm-architectures/"
published: "2026-12-29"
flags: ["unverified"]
risk_notes: "性能値、観察内容、比較結果はLettaによる報告であり、独立した再現・実測は確認していない。投稿文のCampfireに関する機能・設計の主張はこの記事では裏付けられていないため、記事の内容として扱わない。"
type: "article"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/stretchcloud/status/2138262578535252382"]
fetched_at: "2026-12-31T10:51:52.303775+00:00"
---

# Studying Swarm Architectures

## テーマ

- 長時間タスクにおけるマルチエージェントの協調方式を、Message Board、Metaharness、Dynamic Workflowsの3構成で比較する研究記事。対象タスクはLLM推論最適化とFrontierMemory。

## 著者の主張

- Lettaの報告では、同一モデルでもハーネス構成によって結果が変わり、推論最適化タスクでClaude Opus 5.5の平均デコード速度向上率は構成により+12.6%から+42.3%まで変化した。著者は、ワーカー間の直接メッセージングが長時間タスクでの協力に寄与したと述べ、Message BoardとDynamic Workflowsが全体として強く、Metaharnessは両タスクで低い結果だったと報告している。

## 裏取り・注意点

- 記事に比較対象、モデル、タスク条件、使用ハーネス、評価指標が記載されている。推論最適化では8基のB300 GPUを備えたノードを6時間使用し、固定された170件のリクエスト再生に対するベースラインからのデコード速度向上率を評価したと説明している。数値と効果は記事著者の実験報告で、独立検証済みの実測値ではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Letta, “Studying Swarm Architectures” — https://www.letta.com/blog/studying-swarm-architectures/

## 変更履歴

- 2026-12-31: 初回登録
