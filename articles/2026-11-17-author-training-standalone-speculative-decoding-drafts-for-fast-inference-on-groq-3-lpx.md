---
name: "Training Standalone Speculative Decoding Drafts for Fast Inference on Groq 3 LPX"
genre: "article"
url: "https://nvidia.github.io/Model-Optimizer/announcements/20261117-qwen38-27b-external-drafts-lpx.html"
published: "2026-11-17"
flags: []
type: "article"
added: "2026-12-24"
first_seen: "2026-12-24"
risk_notes: ""
sources: ["https://x.com/cutetoxicguy/status/2123091364590076333"]
fetched_at: "2026-12-24T08:32:19.117879+00:00"
---

# Training Standalone Speculative Decoding Drafts for Fast Inference on Groq 3 LPX

## テーマ

- Qwen3.8-27B向けの独立した投機デコード用ドラフトモデルを、ModelOptで学習する手順と、Groq 3 LPX上のパイプライン方式についての技術記事。

## 著者の主張

- 著者らは、ドラフトとターゲットを別ハードウェアで動かせる独立型モデルと、ドラフト提案とターゲット検証を並行する方式を説明している。記事のSPEED-Bench比較では、ドラフト長16で4Bモデルが平均5.58トークン、0.8Bが3.92、Llama 3.2 1B由来が3.42、ターゲットのMTPヘッドが3.81（検証トークンを含む）と報告。これらは著者らによる測定結果であり、受理長の比較であってエンドツーエンド速度そのものではない。

## 裏取り・注意点

- 記事には、語彙置換の段階（埋め込みの再構築、共通トークン行のコピー、出力ヘッドと特殊トークンの設定）、学習データと損失の説明、Llamaドラフト用の学習設定およびコマンドが掲載されている。記事記載の手順を知るための一次資料として採用。記事内の性能値はNVIDIAの報告で、独立実測ではない。手順の実行・再現性および実用環境での効果は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- NVIDIA Model Optimizer公式記事。著者: Peter Hicks、Bear Xiong、Arash Taheri-Dezfouli、Charlie Wang、Seth Weidman、Andrew Ling。

## 変更履歴

- 2026-12-24: 初回登録
