---
name: "生成AI研究室(221): tela v0.5.24のLiteCa step cacheとTaoMate-RefVSR 2Kアップスケーラ"
genre: "article"
url: "https://make-profit.net/2026/12/18/genai-lab-221-tela-v0-5-24-dec-18-liteca-step-cache-low-rank-adaln-1-70x-to-1-88x-dit-euler-25-step-base-h3-native-taomate-refvsr-2k-upscaler-73f-576x1024-to-1152x2048-rtx-4090-32-6s-rtx-3090-73-1s-1/"
published: "2026-12-18"
flags: ["unverified"]
risk_notes: "記事の実機検証は未実施。DiT 1.70〜1.88倍、TaoMate-RefVSRのGPU別処理時間・VRAM値などは記事が参照する作者資料に基づく報告であり、独立実測ではない。再現条件や環境差による変動を含め、実用性能は未確認。"
type: "article"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/Phantom_202601/status/2133686836656767406"]
fetched_at: "2026-12-24T23:34:35.549813+00:00"
---

# 生成AI研究室(221): tela v0.5.24のLiteCa step cacheとTaoMate-RefVSR 2Kアップスケーラ

## テーマ

- tela v0.5.24で追加されたLiteCa step cacheと、TaoMate-RefVSRによる動画の2K潜在アップスケールを紹介する技術記事。LiteCaは決定的ODEスケジュールの10 step以上を対象とする設定として説明され、TaoMate-RefVSRはネイティブ対応の利用例とともに扱われている。

## 著者の主張

- 記事は、LiteCaを素のH3・25 stepで使った際のDiT 1.70〜1.88倍という速度値、およびTaoMate-RefVSRで73フレームを処理した際のRTX 4090で32.6秒、RTX 3090で73.1秒、12GB予算内という値を紹介している。いずれも記事が参照する作者資料の報告で、記事著者は未実測と明記している。

## 裏取り・注意点

- 公式tela v0.5.24リリースはLiteCa step cacheとネイティブTaoMate-RefVSR 2K video upscalerの追加を記載。公式CLI資料では`--step-cache liteca`を10 step以上の決定的ODEスケジュール向けとして説明している。記事の具体的な速度・画質・VRAM値は独立検証されていないため、環境をまたぐ性能保証としては扱えない。ナレッジ記事としての手順・機能紹介であり、実用性と再現性は未確認（unverified）。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事: https://make-profit.net/2026/12/18/genai-lab-221-tela-v0-5-24-dec-18-liteca-step-cache-low-rank-adaln-1-70x-to-1-88x-dit-euler-25-step-base-h3-native-taomate-refvsr-2k-upscaler-73f-576x1024-to-1152x2048-rtx-4090-32-6s-rtx-3090-73-1s-1/
公式tela v0.5.24リリース: https://github.com/sfumato-ai/tela/releases
公式CLI資料: https://github.com/sfumato-ai/tela/blob/main/docs/cli.md

## 変更履歴

- 2026-12-24: 初回登録
