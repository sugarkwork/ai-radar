---
name: "PGU-Decoder: Prior-Guided Unified Decoding for Industrial Road-Network Map Updating"
genre: "article"
url: "https://arxiv.org/abs/2611.23936"
published: "2026-11-18"
flags: ["unverified"]
risk_notes: "品質スコア98%超、手動検証コスト95%削減、更新頻度の週次から毎時への変更は著者らの報告であり、独立実測として確認していない。"
type: "article"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/arnaudmercier/status/2136141350269603912"]
fetched_at: "2026-12-24T18:17:42.223851+00:00"
---

# PGU-Decoder: Prior-Guided Unified Decoding for Industrial Road-Network Map Updating

## テーマ

- 道路ネットワーク地図更新における、交差点内道路ネットワーク生成、合流・分岐検出、走行可能領域検出を統一的に扱うデコーダの論文。

## 著者の主張

- 著者らは、道路形状上のサンプル点から点単位の事前クエリを作るPrior Query Module (PQM)、点表現をインスタンス表現へ集約する処理、インスタンス間依存を捉えるRelational Graph Attention Network (RGAT)、タスク別ヘッドからなる構成を提案している。論文の要旨では、中国の360超の都市での地図更新において7つのベースラインを上回り、AutoNavi Mapへの導入後に3タスクすべてで品質スコア98%超、手動検証コスト95%削減、更新頻度を週次から毎時にしたと報告している。これらは著者らの主張である。

## 裏取り・注意点

- arXivの一次資料で論文タイトル、要旨、著者、投稿履歴を確認。v1の投稿日は2026-11-18、ページには2026-12-22改訂のv2とKDD 2027 ADS Track採択の記載がある。性能・運用効果について独立した実測は確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文ページ: https://arxiv.org/abs/2611.23936

## 変更履歴

- 2026-12-24: 初回登録
