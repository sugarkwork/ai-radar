---
name: "Human-Readable Values Improve Hallucination Detection by Decision Models"
genre: "eval"
url: "https://arxiv.org/abs/2612.46346"
published: "2026-12-29"
flags: []
type: "article"
added: "2027-01-01"
first_seen: "2027-01-01"
risk_notes: ""
sources: ["https://x.com/rS_alonewolf/status/2138757109294735758"]
fetched_at: "2027-01-01T00:26:54.008593+00:00"
---

# Human-Readable Values Improve Hallucination Detection by Decision Models

## テーマ

- ツール結果を使ってエージェントの返信を検証するdecision modelについて、ツール結果の表記形式が判定精度に与える影響を調べた研究。日付・時刻・金額を人間が読みやすい形式で提示する方法を扱う。

## 著者の主張

- 著者は、6つの二値特性による64形式を比較し、日付・時刻・金額を人間が読みやすく表記する特性が、他の特性の組み合わせ全体で平均+13.8精度ポイントの主効果を持ったと報告している。この表記変換を単独で適用した条件では、精度が84.0%から97.4%に上昇した。別の200件比較では、最良表現のdecision modelが97.5%、LLM judgeが98.5%で、判定コストは約1/90と報告されている。これらは論文内の実験結果であり、他の環境で同じ性能やコストが得られることを保証しない。

## 裏取り・注意点

- arXivの要旨と投稿履歴を確認した。要旨では、84.0%から97.4%は人間可読表記を単独適用した結果、約1/90のコストは別の200件比較の結果として説明されている。著者は曜日と現地時刻の明示が改善に寄与したと報告している。独立追試や個別環境での再現性は確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Kofoworola David-Okesola, “Human-Readable Values Improve Hallucination Detection by Decision Models: A Pre-Specified Study of Tool-Result Formats for Reply Validation,” arXiv:2612.46346. arXiv掲載の要旨と投稿履歴を参照。

## 変更履歴

- 2027-01-01: 初回登録
