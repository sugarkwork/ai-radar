---
name: "Gated DeltaNet-2: Decoupling Erase and Write in Linear Attention"
genre: "article"
url: "https://arxiv.org/abs/2605.22791"
published: "2026-05-21"
flags: []
type: "article"
added: "2027-01-02"
first_seen: "2027-01-02"
risk_notes: ""
sources: ["https://x.com/NVIDIAAI/status/2130062717402898628"]
fetched_at: "2027-01-02T11:40:57.815794+00:00"
---

# Gated DeltaNet-2: Decoupling Erase and Write in Linear Attention

## テーマ

- 線形アテンションの再帰状態更新で、既存情報の消去と新情報の書き込みを別々に制御する Gated Delta Rule-2 を提案する論文。

## 著者の主張

- 著者らは、チャネル単位の erase gate と write gate を分離し、既存の Gated DeltaNet と KDA を一般化すると説明している。1.3Bパラメータ、FineWeb-Edu 100Bトークンでの評価では、比較対象の Mamba-2、Gated DeltaNet、KDA、Mamba-3 系モデルに対し、言語モデリング、常識推論、検索タスクで総合的に強い結果を報告。長文脈の RULER needle-in-a-haystack 評価で利点が目立つとしている。これらは論文記載のモデル規模・学習条件・ベンチマークでの著者報告であり、任意のモデルや利用条件での効果を示すものではない。

## 裏取り・注意点

- arXiv本文の概要で、チャネル単位の消去ゲート b_t と書き込みゲート w_t、chunkwise WY アルゴリズム、ゲートを考慮した逆伝播の提案を確認。結果は著者らの実験報告で、独立した再現確認はしていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 論文本文・概要および arXiv に表示された投稿日: https://arxiv.org/abs/2605.22791

## 変更履歴

- 2027-01-02: 初回登録
