---
name: "Inkling 2 Mini, First Impressions"
genre: "article"
url: "https://peaster.io/articles/local-LLMs/inkling-2-mini-first-impressions"
published: "2026-11-21"
flags: ["unverified"]
risk_notes: "性能値とモデル評価は記事著者の報告で、独立した実測ではない。記事は測定条件の違いによる比較の限界を説明し、長文デコードの初期値を訂正している。実用時の再現性は未確認。"
type: "article"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/mapte_fireball/status/2124428813019095116"]
fetched_at: "2026-12-27T00:00:09.357687+00:00"
---

# Inkling 2 Mini, First Impressions

## テーマ

- Inkling 2 Miniを2枚のRTX 3090（NVLink）で実行するため、著者がvLLMのAmpere向け移植と調整を行った記事。カーネル交換、複数のパッチ、調整内容、実行設定、ベンチマークやモデル評価を記載している。

## 著者の主張

- 著者によると、移植版は付属のDSparkドラフターを使用でき、記事記載の設定では196,608トークンのコンテキストで動作した。著者は複数のプロンプト条件で生成・入力速度を測定し、後続更新ではカーネルやNVLink関連の変更による速度向上も報告している。これらは著者の環境での報告値であり、他の環境での性能を保証しない。

## 裏取り・注意点

- 記事には、使用ハードウェア、モデル形式、KV設定、コンテキスト長、プロンプト条件や測定方法の説明がある。著者自身が、他プロジェクトとの公表値はプロンプトや設定が異なるため単純比較できないと説明している。また、長文デコードの初期測定が反復的な文章で高く出たとして訂正し、後の値を通常の文章で測り直したものとしている。性能・品質の結果は著者の報告であり、独立実測や実用時の再現性は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事本文: https://peaster.io/articles/local-LLMs/inkling-2-mini-first-impressions

## 変更履歴

- 2026-12-27: 初回登録
