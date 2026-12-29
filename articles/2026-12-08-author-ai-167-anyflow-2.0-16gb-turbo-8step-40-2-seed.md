---
name: "生成AI研究室(167) AnyFlow 2.0を16GBで——Turbo 8stepより40%短く、参照2人が分かれ、同じseedで同じ映像が出た"
genre: "video-gen"
url: "https://make-profit.net/2026/12/08/genai-lab-167-anyflow-2-0-on-16gb-rtx-5060-ti-minimax-h3-ref2va-int8-4-step-vs-turbo-8-step-263s-vs-442s-40-pct-shorter-two-refs-stay-separate-same-seed-identical-output-comfyui-0-47-official-node-dec/"
published: "2026-12-08"
flags: ["unverified"]
risk_notes: "記事の初期測定はbasis headが実行時に適用されていない状態だったと、作者が記事内の続報で訂正している。公式PRも未修正経路ではheadが適用されないことを説明しているため、263秒対442秒などの記事中の測定値は修正前の条件の報告として扱う。修正版の同条件での再測定結果はこの記事からは確認できない。作者の実測報告であり、独立実測ではない。"
type: "article"
added: "2026-12-29"
first_seen: "2026-12-29"
sources: ["https://x.com/Phantom_202601/status/2130414215836094856"]
fetched_at: "2026-12-29T00:45:20.168997+00:00"
---

# 生成AI研究室(167) AnyFlow 2.0を16GBで——Turbo 8stepより40%短く、参照2人が分かれ、同じseedで同じ映像が出た

## テーマ

- ComfyUIでMiniMax H3 Ref2VA向けAnyFlow 2.0の4ステップLoRAを使い、Turbo 8stepと生成時間などを比較した作者の実験記録。

## 著者の主張

- 作者はWindows、RTX 5060 Ti 16GB、ComfyUI 0.47.0などの環境で、同じ参照画像2枚・文章・seedを使った5秒動画を各2回生成したと記載。記事の集計ではTurbo 8stepが平均442.2秒、AnyFlow 2.0 4stepが263.0秒。これらは作者の報告値。

## 裏取り・注意点

- 記事はモデル土台、LoRA、解像度、フレーム数、sampler、scheduler、依存バージョン、ログ、未完了だった公式サンプルの条件を記録している。記事の続報では、当初の実行でbasis headが実際には適用されていなかったと作者が訂正。NVlabsのPR #21も、ComfyUIがtransformer_optionsを位置引数で渡すため未修正コードではheadが適用されず、修正後に適用されると説明している。PR本文の検証報告はPR提出者によるもので、独立実測とは区別する。記事中の速度値を修正版の挙動や一般的な速度差の証明として扱わないこと。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事本文・公開日：[作者の記事](https://make-profit.net/2026/12/08/genai-lab-167-anyflow-2-0-on-16gb-rtx-5060-ti-minimax-h3-ref2va-int8-4-step-vs-turbo-8-step-263s-vs-442s-40-pct-shorter-two-refs-stay-separate-same-seed-identical-output-comfyui-0-47-official-node-dec/)。basis headの未適用と修正内容：[NVlabs/AnyFlow PR #21](https://github.com/NVlabs/AnyFlow/pull/21)。

## 変更履歴

- 2026-12-29: 初回登録
