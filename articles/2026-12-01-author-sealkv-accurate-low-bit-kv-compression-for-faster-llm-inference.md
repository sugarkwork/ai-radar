---
name: "SealKV: Accurate Low-Bit KV Compression for Faster LLM Inference"
genre: "article"
url: "https://arxiv.org/abs/2612.02036"
published: "2026-12-01"
flags: ["unverified"]
risk_notes: "性能・精度の数値は論文著者らが記載した評価結果であり、独立に再測定していない。投稿文にある「Princeton and Amazon Annapurna Labs」の所属説明は、確認したarXivページの著者欄では裏付けられない。"
type: "article"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/crazyMLguy/status/2131895229020258446"]
fetched_at: "2026-12-27T06:46:25.561819+00:00"
---

# SealKV: Accurate Low-Bit KV Compression for Faster LLM Inference

## テーマ

- LLM推論時のKVキャッシュを低ビット量子化で圧縮し、メモリ使用量とデコード速度を改善する手法SealKVを提案する論文。

## 著者の主張

- 論文の要旨では、SealKVはトレリス符号化量子化を継続的に増えるKVキャッシュに適用し、トークンが揃ったブロックを一度だけ符号化すると説明している。融合した逆量子化・attentionカーネルは符号を直接読み、値をメモリへ書き戻さずレジスタ上で再構成すると記載。著者らは、キャリブレーションなしで3 bit以上では実質的に損失なし、2 bitではKVメモリを6.6倍縮小、64KコンテキストでBF16比のピークデコードスループットが4 bitで2.81倍、2 bitで3.44倍と報告している。

## 裏取り・注意点

- 上記の方式と数値は論文の要旨に記載された著者らの説明・評価結果。独立実測ではない。元投稿の研究機関に関する説明は、確認したarXivページの著者欄からは確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文ページ（タイトル、著者、提出日、要旨）：https://arxiv.org/abs/2612.02036

## 変更履歴

- 2026-12-27: 初回登録
