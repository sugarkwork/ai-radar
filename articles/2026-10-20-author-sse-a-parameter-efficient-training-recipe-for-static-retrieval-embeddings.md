---
name: "SSE: A Parameter-Efficient Training Recipe for Static Retrieval Embeddings"
genre: "article"
url: "https://doi.org/10.63211/j.p.26.204501"
published: "2026-10-20"
flags: ["unverified"]
risk_notes: "学習設定と評価結果は著者が論文で報告した内容で、ここでは独立した再現・実機検証を確認していません。掲載ページの利用条件は閲覧・ダウンロードに限られ、再配布は禁止と記載されています。"
type: "article"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/peony__snow/status/2135340753354428605"]
fetched_at: "2026-12-23T06:17:22.304154+00:00"
---

# SSE: A Parameter-Efficient Training Recipe for Static Retrieval Embeddings

## テーマ

- 静的な検索用埋め込みモデル SSE の学習レシピ。固定トークナイザーとトークン埋め込み表を使い、平均プーリング後に Separable DyT を適用する構成を説明しています。

## 著者の主張

- 著者は、対照学習と Matryoshka prefix supervision、15 ソースの学習データ、1 epoch の学習を組み合わせたレシピを報告しています。設定例は AdamW、BF16、学習率 0.1、cosine decay、warmup ratio 0.1、デバイスあたり batch size 2,048、gradient accumulation 4、実効 batch size 8,192 です。評価結果として、NanoBEIR English の nDCG@10 は 256 次元で 0.5036、512 次元で 0.5159 と記載されています。これらは論文中の著者報告です。

## 裏取り・注意点

- ICAITD 2026 の論文ページと掲載 PDF で著者、タイトル、公開日、手順を確認しました。公開ページは公開日を 2026-10-20 と記載しています。学習手順は論文そのものを出典とし、独立した再現性確認はしていません。掲載ページには論文の二次配布禁止が明記されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- ICAITD 2026 論文ページと、同ページからリンクされた掲載 PDF。

## 変更履歴

- 2026-12-23: 初回登録
