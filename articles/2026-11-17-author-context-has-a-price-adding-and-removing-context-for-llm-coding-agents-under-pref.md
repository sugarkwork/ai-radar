---
name: "Context Has a Price: Adding and Removing Context for LLM Coding Agents under Prefix Caching"
genre: "article"
url: "https://arxiv.org/abs/2611.22238"
published: "2026-11-17"
flags: ["unverified"]
risk_notes: "実験結果とKFET-1の効果は著者らの報告で、独立した再現確認はしていない。評価は記載されたオープンモデル、エージェント、ベンチマークおよび課金条件に基づくため、別のモデルや提供者、実運用での費用削減を保証しない。"
type: "article"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/arnaudmercier/status/2136158051904192917"]
fetched_at: "2026-12-24T18:32:19.464524+00:00"
---

# Context Has a Price: Adding and Removing Context for LLM Coding Agents under Prefix Caching

## テーマ

- prefix cachingを使うLLMコーディングエージェントで、検索コードなどのコンテキスト追加や古い観測の削除が、後続リクエストのトークン費用とエージェントの行動にどう影響するかを扱う。

## 著者の主張

- 著者らは、未キャッシュ入力・キャッシュ済み入力・出力を分けて費用を計算し、キャッシュ価格やエージェントの行動変化を含めて比較する方法を提示。本文では、削除した位置より後ろのprefix cacheが無効になる費用も考慮する損益分岐条件 R·c·B > (1−c)·S を示す。また、観測を末尾で折りたたむKFET-1を提案し、複数のモデル・ベンチマーク・課金条件で得た実験結果を報告している。

## 裏取り・注意点

- arXiv本文で、公開日、実験設定、計算式、著者らの主張を確認。論文は20,000回超（改訂版要旨では23,000回超）の実行を報告するが、掲載した性能・費用の数値は著者らの実験結果で、独立実測ではない。損益分岐式は行動を固定した場合の条件であり、本文もエージェントの反応を保証しないと明記している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文本文（v2）: https://arxiv.org/html/2611.22238v2

## 変更履歴

- 2026-12-24: 初回登録
