---
name: "H3 Royaleの同一seed比較とショット・橋方式による長尺動画の手順"
genre: "article"
url: "https://make-profit.net/2026/12/09/genai-lab-171-h3-royale-comfyui-render-one-scene-many-ways-same-seeds-arms-sweeps-results-page-side-by-side-rating-long-scenes-shots-then-bridges-no-copy-of-copy-degradation-16-shots-2m34s-clerveu-mit/"
published: "2026-12-09"
flags: ["unverified"]
risk_notes: "記事内の効果・作例・作者の経験談は記事および配布者の説明に基づくもので、独立した実機検証は未確認。特に「橋方式で長尺でも劣化が積まれない」という効果は配布者の説明であり、一般的な性能保証ではない。"
type: "article"
added: "2026-12-29"
first_seen: "2026-12-29"
sources: ["https://x.com/Phantom_202601/status/2130418088097218830"]
fetched_at: "2026-12-28T23:59:49.169653+00:00"
---

# H3 Royaleの同一seed比較とショット・橋方式による長尺動画の手順

## テーマ

- H3 Royaleを使い、MiniMax H3の同一シーンを共通seedで設定違いにレンダーして比較する方法と、独立したショットを先に作り、その間を橋の動画でつなぐ長尺構成を紹介する記事。

## 著者の主張

- 記事は、steps・サンプラー・shift・サイズ・LoRA・モデル・プロンプト文言などをarm単位で変え、複数seedでレンダーして結果ページ上で比較・採点できると説明する。長尺ではショットを独立生成し、両隣のショットの実フレームを橋の両端に固定して間を生成する。記事中の「3seedが最低」「schedulerの違いが画質差につながった」「16ショットと15橋で2分34秒」などは、記事が紹介する作者の経験談・作例としての報告。

## 裏取り・注意点

- 配布者の公式READMEで、同一seedの複数設定比較、結果ページでの横並び表示・採点、ストーリーボードから長尺を作る機能を確認した。公式READMEは「same seeds」で各版をレンダーするとし、ショット間を両側に固定した動画で埋める説明を掲載している。必要条件としてネイティブMiniMax H3対応のComfyUI、H3モデル一式、ffmpegを挙げ、スターターワークフロー用にFantastic H3 Prompt Builderを案内。配布者は未保守の意向を明記している。これらの機能説明と効果は配布者・記事の記述で、第三者の再現や独立測定は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事本文（公開日および手順・著者の主張）：https://make-profit.net/2026/12/09/genai-lab-171-h3-royale-comfyui-render-one-scene-many-ways-same-seeds-arms-sweeps-results-page-side-by-side-rating-long-scenes-shots-then-bridges-no-copy-of-copy-degradation-16-shots-2m34s-clerveu-mit/
配布者の公式README（機能・依存条件・ライセンス）：https://github.com/Clerveu/ComfyUI-H3-Royale

## 変更履歴

- 2026-12-29: 初回登録
