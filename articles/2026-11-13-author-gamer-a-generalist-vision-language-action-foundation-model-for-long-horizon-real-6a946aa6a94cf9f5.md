---
name: "Gamer: A Generalist Vision-Language-Action Foundation Model for Long-Horizon Real-Time Game Agent"
genre: "article"
url: "https://mihoyo-gamer.github.io/"
published: "2026-11-13"
flags: ["unverified"]
risk_notes: "記事の性能・効果の数値は著者側の評価結果で、独立実測ではない。CPT scaling studyのチェックポイントは公開されている一方、Honkai: Star Railのデータと同作のデータで学習・微調整した重みは公開されていないと公式ページに記載。"
type: "article"
added: "2026-12-30"
first_seen: "2026-12-30"
sources: ["https://x.com/cutetoxicguy/status/2125839470851236232"]
fetched_at: "2026-12-30T13:35:34.412228+00:00"
---

# Gamer: A Generalist Vision-Language-Action Foundation Model for Long-Horizon Real-Time Game Agent

## テーマ

- Gamerは、ゲーム画面の画像を入力として受け取り、キーボードとマウスの操作を出力する長時間タスク向けのゲームエージェント研究。公式ページでは、Honkai: Star Railの進行デモと、複数の2D・3Dゲーム環境を対象とした評価を紹介している。

## 著者の主張

- 著者らの説明では、画面を5 Hzで観測し、各200 ms区間についてマウス移動と6個の33 msキー状態ブロックを予測することで30 Hz制御を行う。学習は継続事前学習、タスク指示付き調整、Temporal-Aware GRPOによるオンライン強化学習の段階で構成し、推論基盤Streaming-vLLMはKVキャッシュ再利用や早期アクション送出などを用いる。ページ掲載の性能値や効果は著者側の評価・説明である。

## 裏取り・注意点

- 研究ページと論文は、スクリーン観測と標準的なキーボード・マウス操作を用いる方式、学習構成、評価範囲を説明しており、投稿の主要な技術説明と整合する。arXivの初回投稿日は2026-11-13。公式ページはCPT scaling studyのチェックポイント公開を記載する一方、Honkai: Star Railのデータおよび同作データで学習・微調整したモデル重みは公開しないとしている。独立した再現や実機での動作確認は行っていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 公式研究ページ: https://mihoyo-gamer.github.io/\narXiv論文・投稿日: https://arxiv.org/abs/2611.18397

## 変更履歴

- 2026-12-30: 初回登録
