---
name: "Think Long, Read Once: Reasoning Models Still Pay for the Size of Their Input"
genre: "article"
url: "https://arxiv.org/abs/2612.46915"
published: "2026-12-29"
flags: ["unverified"]
risk_notes: "数値は著者らが記載した実験結果で、独立した再現・実測は未確認。評価は論文記載のモデル・タスク・設定に基づき、一般のLLMや任意の文書量で同じ効果が得られることを示すものではない。"
type: "article"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/rS_alonewolf/status/2138735192378593611"]
fetched_at: "2027-01-01T00:29:17.720073+00:00"
---

# Think Long, Read Once: Reasoning Models Still Pay for the Size of Their Input

## テーマ

- 長い入力からの多段検索で、候補事実の数が増えると固定された入力KVキャッシュが検索を妨げる問題と、推論途中でKVキャッシュの一部を更新する手法を調べた研究。

## 著者の主張

- 著者らは、推論途中で判明した関連行について全層のK/Vを更新し、関連する推論末尾を再処理する sparse KV refresh を提案。論文要旨では、更新対象は行全体の0.23%で、キャッシュ容量を増やさず誤読の86.6%を修正したと報告している。これは著者らの実験結果であり、一般的な性能保証ではない。

## 裏取り・注意点

- arXiv掲載の論文本文で手法、数値、対象モデルと評価設定を確認。主な実験ではQwen3-8B/14B/32BとMagistral-24Bを使用し、表形式の多段質問応答やWikipedia文章、MuSiQue等を評価している。論文はオンライン適用時にトリガー遅延と再計算コストが制約になるとも述べる。独立再現や実運用での有効性は確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [arXiv:2612.46915 — Think Long, Read Once: Reasoning Models Still Pay for the Size of Their Input](https://arxiv.org/abs/2612.46915)

## 変更履歴

- 2027-01-01: 初回登録
