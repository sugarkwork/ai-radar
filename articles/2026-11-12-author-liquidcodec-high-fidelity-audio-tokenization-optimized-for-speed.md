---
name: "LiquidCodec: High-Fidelity Audio Tokenization Optimized for Speed"
genre: "article"
url: "https://www.liquid.ai/blog/liquidcodec"
published: "2026-11-12"
flags: []
type: "article"
added: "2026-12-12"
first_seen: "2026-12-12"
risk_notes: ""
sources: ["https://x.com/ai_hakase_/status/2121363480850625010"]
fetched_at: "2026-12-12T16:41:31.817506+00:00"
---

# LiquidCodec: High-Fidelity Audio Tokenization Optimized for Speed

## テーマ

- LiquidCodecの設計思想、学習方法、音声再構成と音声生成の評価結果を解説するLiquid AIの公式技術記事。LiquidCodecは音声を言語モデル向けの離散トークンに変換し、トークンから音声を復元するストリーミング音声コーデックとして紹介されている。

## 著者の主張

- 記事によると、LiquidCodecは24 kHz音声、12.5 Hzフレームレートで動作し、GFSQを使って各フレームの複数コードブックを並列予測しやすくする設計。エンコーダとデコーダを対称にし、エンコーダを完全因果型にしたほか、デコーダがスペクトル係数を直接予測して段階的アップサンプリングを避けるとしている。学習は107言語・約264,000時間のデータでの事前学習と、24 kHz以上の高品質音声約55,000時間での敵対的損失を用いた微調整の二段階で、さらに量子化対応学習を行ったと説明。評価では、Liquid AIはApple M4 Maxの単一CPUスレッド、FP32で約361倍実時間のエンコードと約87倍実時間のデコードを報告し、8評価セットでの再構成指標やゼロショットTTS指標についても比較結果を掲載している。これらの設計効果・性能値は記事の著者であるLiquid AIの説明と測定報告であり、独立実測を示すものではない。

## 裏取り・注意点

- 公式モデルカードでも、対称・因果型のLFM3エンコーダ／デコーダ、GFSQ、24 kHzモノラル音声、12.5 Hz、ストリーミング対応、および記事記載のCPU速度評価条件が確認できる。モデルカードは音声で学習・評価したとし、音楽・歌唱・環境音での品質は未評価と明記している。記事の評価条件はベンチマークと比較設定を記載するが、ここでの記述から独立機関による再現結果までは確認できない。実用環境での性能や品質は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Liquid AI公式ブログ「LiquidCodec: High-Fidelity Audio Tokenization Optimized for Speed」（2026-11-12）。技術構成・学習・評価条件・著者の結果報告: https://www.liquid.ai/blog/liquidcodec
公式モデルカード（仕様、実行例、ライセンス、評価の限界）: https://huggingface.co/LiquidAI/Liquid-Codec

## 変更履歴

- 2026-12-12: 初回登録
