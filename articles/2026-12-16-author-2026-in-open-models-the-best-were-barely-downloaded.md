---
name: "2026 in open models: the best were barely downloaded"
genre: "article"
url: "https://benchlm.ai/blog/posts/2026-in-open-models"
published: "2026-12-16"
flags: ["unverified"]
risk_notes: "数値・順位・推奨はBenchLMの記事および同サイトの集計・ランキングに基づくもので、独立した再集計や実機でのモデル実行は確認していない。記事はHugging Faceのダウンロード数に自動取得リクエストが含まれ、利用者数や品質を示さないと説明している。"
type: "article"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/TiagerBao/status/2139003715625586692"]
fetched_at: "2027-01-02T10:20:57.004937+00:00"
---

# 2026 in open models: the best were barely downloaded

## テーマ

- 2026年のオープンウェイトLLMについて、BenchLMの順位とHugging Faceのダウンロード数が一致しない状況を分析し、ローカル利用を想定したモデル選びの考え方を示す。

## 著者の主張

- BenchLMの集計では、2026年12月8日時点の上位10モデルは対象3,757モデルのダウンロード数の1.17%を占め、同じ順位表で23位のQwen3.8-27Bは単独で7.5%を占めた。上位ダウンロード群は小型モデルに偏り、上位評価群は大型モデルに偏るため、著者は先に利用可能なメモリでモデル規模を絞り、その範囲内で順位を比較する方法を提案する。記事の12月31日更新では、BenchLM順位上の最上位モデルをDeepSeek V4.1 Flash 1214（79.3）、単機向け規模の最上位をQwen4-35B-A3B（58.3）としている。これらは記事著者によるデータ解釈・推奨であり、独立した実機比較の結果ではない。

## 裏取り・注意点

- 記事は、12月8日のダウンロード調査についてHugging Faceのhub-statsデータセットを参照し、Hugging Faceの説明としてモデルファイルへのリクエストが人・スクリプトの双方から生じる点を挙げている。BenchLMの方法論ページは、同サイトが自ら評価を実行せず、ベンチマーク提供者や外部評価者、モデル開発元が公開した結果を集めると説明している。記事中の集計値やモデル順位は本調査では独立再計算していない。また、記事の12月31日更新は新しいダウンロード集計ではなく、同日時点の順位更新と明記されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事本文・公開日: https://benchlm.ai/blog/posts/2026-in-open-models
BenchLMのランキング方法論: https://benchlm.ai/methodology
Hugging Face hub-statsデータセット: https://huggingface.co/datasets/cfahlgren1/hub-stats
Hugging Faceのダウンロード数の説明: https://huggingface.co/docs/hub/models-download-stats

## 変更履歴

- 2027-01-02: 初回登録
