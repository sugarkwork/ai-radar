---
name: "生成AI研究室(225) NVIDIA SoloSpec——LoRAによる自己投機的デコーディングの仕組みと公表ベンチマーク"
genre: "article"
url: "https://make-profit.net/2026/12/18/genai-lab-225-nvidia-solospec-dec-12-weights-llm-drafts-itself-with-lora-no-separate-draft-model-qwen3-8-27b-two-pass-92m-3-07x-rtx-pro-6000-2-45x-gb300-3-32x-dgx-spark-one-pass-402m-3-65x-nvfp4-sglan/"
published: "2026-12-19"
flags: ["unverified"]
risk_notes: "記載の速度向上値はNVIDIAのベンチマーク報告であり、この記事の筆者による独立実測ではない。記事公開時点と現在の一次資料ではチェックポイントの公開状況に差があるため、Qwen3-8B等の配布状況はNVIDIAの更新ページを参照。個別環境での再現性・実用性能は未確認。"
type: "article"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/Phantom_202601/status/2133767087697092961"]
fetched_at: "2026-12-24T12:43:17.202028+00:00"
---

# 生成AI研究室(225) NVIDIA SoloSpec——LoRAによる自己投機的デコーディングの仕組みと公表ベンチマーク

## テーマ

- NVIDIA SoloSpecの自己投機的デコーディング方式と、Qwen3.8-27Bを中心としたNVIDIA公表ベンチマークの条件・比較値を解説する記事。

## 著者の主張

- 記事は、LoRAを有効にした同一モデルが複数トークンを並列に下書きし、LoRAを無効にした凍結ベースモデルが候補を検証する仕組みを説明する。記事が紹介するQwen3.8-27Bの幾何平均速度比は、RTX PRO 6000でtwo-pass 3.07倍・one-pass 3.15倍、GB300で2.45倍・3.51倍、DGX Sparkで3.32倍・3.65倍。記事は数値をNVIDIA公表値とし、筆者は未実測と明記している。

## 裏取り・注意点

- NVIDIA Researchの公式ページは、LoRAを使った並列draftと、LoRAを切った因果的verifyの構成、同じprefix cacheの利用、Qwen3-8Bのオンライン学習例を説明している。公式ページのベンチマーク説明ではbatch size 1、GPU・workload別に調整したSGLang autoregressive比較であり、DGX Sparkのone-pass値は以前の論文設定とされる。GitHub READMEではQwen3.8-27B two-passチェックポイントは公開済み、one-passはコード公開・チェックポイント未公開、Qwen3-8BチェックポイントはComing soonと記載。記事掲載時点の配布状況と現在の公式一覧には差がある。この記事自体が具体的な仕組み・比較条件を説明するナレッジ資料であり、記事の説明を独立実測結果とは扱わない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事本文: https://make-profit.net/2026/12/18/genai-lab-225-nvidia-solospec-dec-12-weights-llm-drafts-itself-with-lora-no-separate-draft-model-qwen3-8-27b-two-pass-92m-3-07x-rtx-pro-6000-2-45x-gb300-3-32x-dgx-spark-one-pass-402m-3-65x-nvfp4-sglan/
NVIDIA Research公式ページ: https://nvlabs.github.io/SoloSpec/
公式GitHub README: https://github.com/NVlabs/SoloSpec

## 変更履歴

- 2026-12-24: 初回登録
