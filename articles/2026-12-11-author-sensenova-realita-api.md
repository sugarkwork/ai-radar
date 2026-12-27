---
name: "SenseNova Realitaのオープンソース公開とリアルタイム動画対話API"
genre: "article"
url: "https://www.sensetime.com/cn/news/sensenova-realita-open-source-api-20261211-1238"
published: "2026-12-11"
flags: ["unverified"]
risk_notes: "生成速度、24時間連続生成、画質・動作の安定性などの数値や効果はSenseTime公式記事の報告であり、独立した実測結果ではない。APIは企業向け定向試用として案内されており、一般利用条件や料金は記事に記載されていない。"
type: "article"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/Romka2x/status/2132015820163207341"]
fetched_at: "2026-12-27T05:31:18.085083+00:00"
---

# SenseNova Realitaのオープンソース公開とリアルタイム動画対話API

## テーマ

- SenseTimeが公開したリアルタイム対話型デジタルヒューマン生成モデルSenseNova Realitaと、同社のリアルタイム動画対話APIについて、制御方式、推論構成、API形態、利用例を紹介する公式技術記事。

## 著者の主張

- 記事によると、参照画像とプロンプトを使い、生成中に音声またはテキストの動作指示を更新できる。全体の外観・場面を定めるGlobal Promptと、動作・表情を更新するMotion Promptを使い分け、動作指示は最短17フレームごとに切り替えられるという。SenseTimeは、8枚のRTX 5090とLightX2VのFP8構成で768p時にRefA2V 24.8 fps、RefA2VA 25.3 fps、544p時に4枚のRTX 5090で27.77 fpsを得たと報告している。記事では、基礎版APIは既存の音声合成・LLMシステムと組み合わせる形、Agent版は音声対話とLLMを含む形として説明されている。

## 裏取り・注意点

- 記事そのものがSenseTime公式の一次資料であり、公開日と上記の機能・構成・性能値の記載を確認した。これらの性能値や品質評価は記事中の同社による報告で、独立検証ではない。APIは企業向けの定向試用として案内されている。価格や一般利用の申込条件はこの記事から確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- SenseTime公式記事「SenseNova Realita 开源发布：边生成边换动作，单次生成可达24小时，同步上线API」。記事内にGitHub配布先としてOpenSenseNova/SenseNova-Realita、推論エンジンとしてLightX2Vが案内されているが、本候補は配布リポジトリではなく記事として登録。

## 変更履歴

- 2026-12-27: 初回登録
