---
name: "MiniCPM-OCR"
genre: "other"
url: "https://github.com/OpenBMB/MiniCPM-OCR"
repo: "OpenBMB/MiniCPM-OCR"
license: "Apache-2.0"
stars: 1071
language: "TypeScript"
created: "2026-10-27"
updated: "2026-11-19"
forks: 84
open_issues: 5
commits_30d: 46
commit_cadence: "daily"
commits_90d: 100
size_kb: 67289
archived: false
flags: ["unverified"]
risk_notes: "ベンチマーク値や処理効率の向上はREADMEに記載された作者側の主張であり、この確認では独立再現していない。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/thisdudelikesAI/status/2126648149133697030"]
fetched_at: "2026-11-28T20:31:51.865343+00:00"
---

# MiniCPM-OCR

## 出来ること

- 文書やPDFを解析し、テキスト、表、数式、図表、印影などを扱うOCRモデル群。READMEでは、1.0が中国語・英語の文書に対応し、スキャン、写真、曲がったページ、傾きや再撮影を含む入力を対象とすると説明している。領域単位でOCR結果の問題箇所を評価するMiniCPM-OCR Jevも紹介されている。

## 目的・背景

- 文書解析とテキスト認識に特化したモデルを提供する。READMEはMiniCPM-OCR 1.0について、Real5-OmniDocBenchのスコア93.68や、DSparkデコード利用時の処理効率向上を掲げている。これらはREADMEに記載されたベンチマーク・性能主張であり、独立した実測結果ではない。

## 依存関係

- READMEは、pip SDK、公式Dockerイメージ、モデルウェイトを案内し、推論バックエンドとしてvLLM、SGLang、llama.cpp、Ollamaを挙げている。具体的な導入方式ごとの依存関係は、リンク先の各ガイドを参照。

## 実行条件

- READMEは、ローカル実行、Docker、API利用、対応モバイルOSでの端末内実行を案内している。必要なハードウェアや各方式の詳細なバージョン要件は、該当する導入ガイドで確認する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuick Start、pip SDK、モデルウェイト、Docker deployment、Local Deploymentの案内から、目的に合う実行方法を選ぶ。モデルガイドはdocs/minicpm_ocr_1dot0_en.md、導入チュートリアルはdocs/minicpm_ocr_tutorial_en.md。

## 変更履歴

- 2026-12-04: 初回登録
