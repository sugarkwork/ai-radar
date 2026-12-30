---
name: "LexA: Scaling Language Model Adaptation Beyond GPU Memory"
genre: "article"
url: "https://arxiv.org/abs/2612.45385"
published: "2026-12-28"
flags: ["unverified"]
risk_notes: "投稿文の数値は異なる評価条件をまとめている。論文ではQwen2.5-1.5B-BaseとH100 80GBを使った表4で、16K→256Kエントリ時に総学習パラメータが69.9M→840.6M、GPUピークメモリが61.2→63.8 GiB、スループットが約25.6K supervised tokens/sと報告されている。一方、72.28%は合成人物QAでのLoRA r=128、88.76%はLexA 128Kの比較値であり、同じ表4のメモリ拡張と一組の評価結果ではない。数値はいずれも論文著者の実験報告で、独立した再現確認はしていない。"
type: "article"
added: "2026-12-30"
first_seen: "2026-12-30"
sources: ["https://x.com/rS_alonewolf/status/2138187081986027776"]
fetched_at: "2026-12-30T16:16:33.536993+00:00"
---

# LexA: Scaling Language Model Adaptation Beyond GPU Memory

## テーマ

- CPUメモリ上の語彙埋め込みバンクとGPU上の小規模なゲート付きアダプターを組み合わせ、言語モデルの追加学習容量をGPUメモリの増加を抑えながら拡張するLexAを提案する研究論文。

## 著者の主張

- 著者らは、入力トークン列からユニグラム・バイグラム・トライグラムの参照先を決め、必要な埋め込みだけをCPUからGPUへ転送する設計を説明している。論文の表4ではQwen2.5-1.5B-Base、H100 80GB、最大系列長2K、microbatch 8、global batch 32、activation checkpointingなしの条件で、CPUバンクを16Kから256Kへ拡大した際、総学習パラメータは69.9Mから840.6M、GPUピークメモリは61.2から63.8 GiB、スループットは約25.6K supervised tokens/sと報告されている。推論については、batch size 1でdecode throughputが4.7%低下したと報告。これらは論文著者による評価結果。

## 裏取り・注意点

- 論文本文に設計と実験条件が記載されているため、手法・結果を調べる一次資料として採用。合成人物QAの88.76%はLexA 128Kの結果で、72.28%はLoRA r=128の比較結果。投稿文の69.9M→840.6Mおよび61.2→63.8 GiBとは別の比較条件として読む必要がある。論文は、より大きな言語モデルや大規模学習設定の検討が今後の課題とし、実験は事実性・プライバシー・安全性の保証を示すものではないと記している。独立した動作確認・再現実験は未実施。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv掲載論文「LexA: Scaling Language Model Adaptation Beyond GPU Memory」および本文の実験・制限事項。https://arxiv.org/abs/2612.45385

## 変更履歴

- 2026-12-30: 初回登録
