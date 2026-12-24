---
name: "MixFusion in vLLM-Omni: Mixed-Resolution Batching for Diffusion Serving"
genre: "model-serving"
url: "https://vllm.ai/blog/2026-12-07-mixfusion"
published: "2026-12-07"
flags: ["unverified"]
risk_notes: "性能値は記事の著者による特定構成での測定報告であり、独立した実測ではありません。実際の効果は解像度構成や環境に依存するため、記事の手順に沿った再現測定が必要です。"
type: "article"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/OLDPANN/status/2136123470866243627"]
fetched_at: "2026-12-24T17:53:10.772200+00:00"
---

# MixFusion in vLLM-Omni: Mixed-Resolution Batching for Diffusion Serving

## テーマ

- vLLM-OmniのMixFusionは、異なる解像度の互換性がある拡散モデル要求を同じdenoising stepで処理するためのバッチング方式。記事ではQwen-Imageの文生图への統合、チャンク分割とattention時のサンプル分離、H200およびAscend 910B1での測定を解説している。

## 著者の主張

- 著者らは、混合解像度の4画像処理でdenoising step時間がH200で13.7%、Ascend 910B1で5.8%減り、H200のHTTP再生ではスループットが5.9–6.6%向上したと報告している。同サイズ画像の対照条件では通常バッチングに対する速度向上はほぼない。解像度別では512²画像の中央値が短縮する一方、1536²画像は長くなる場合がある。これらは記事記載の実験結果で、一般環境での効果を保証するものではない。

## 裏取り・注意点

- 記事では、Qwen-Imageの現在の対応範囲はtext-to-imageで、編集・参照入力は通常実行になると説明。vLLM-Omni v0.34.0でMixFusionは既定無効。記事記載の起動例は `vllm serve Qwen/Qwen-Image --omni --port 8091 --enable-mixfusion --max-num-seqs 4 --mixfusion-min-chunk-tokens 256 --mixfusion-max-chunks 128`。実際の利用では記事が案内する互換性ガイドも確認し、実トラフィックの解像度構成でスループット、解像度別レイテンシ、メモリ、出力品質を測るよう勧めている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- vLLM公式ブログ記事。著者はYunyang Deng、Desen Sun、Yongxing Ren、Fuyin Wang。

## 変更履歴

- 2026-12-24: 初回登録
