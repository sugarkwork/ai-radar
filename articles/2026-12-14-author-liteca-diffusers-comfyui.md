---
name: "LiteCaの特徴キャッシュ圧縮とDiffusers・ComfyUI対応状況"
genre: "article"
url: "https://make-profit.net/2026/12/14/genai-lab-196-liteca-memory-efficient-feature-caching-nycu-arxiv-2612-06318-cache-vram-90-99-pct-down-minimax-h3-19-56-to-0-39-gib-123-7s-to-41-0s-3-02x-flux-4-88x-test-time-correction-comfyui-node-fl/"
published: "2026-12-14"
flags: ["unverified"]
risk_notes: "性能値は論文著者による特定条件での実験結果で、独立実測ではありません。記事の筆者も実機未検証と記載しています。記事記載の実用性や他環境での再現性は未確認です。"
type: "article"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/Phantom_202601/status/2132238044443165098"]
fetched_at: "2026-12-26T21:54:34.975686+00:00"
---

# LiteCaの特徴キャッシュ圧縮とDiffusers・ComfyUI対応状況

## テーマ

- LiteCaによるDiffusion Transformerの特徴キャッシュ圧縮と推論高速化、およびDiffusers・ComfyUIでの対応範囲を解説する記事。

## 著者の主張

- 記事は、AdaLNゲートの低ランク性を利用して残差キャッシュと集約特徴キャッシュを保持し、Test-Time Correctionで予測誤差を補正する手法としてLiteCaを説明しています。論文のMiniMax-H3設定では、HiCache比でキャッシュ量0.391GiB、遅延40.97秒、速度比3.02倍と紹介。記事によると、公式リポジトリのDiffusers経路はFLUX.1-dev、Qwen-Image-2512、Wan 2.1 T2V、HunyuanVideo 1.0に対応し、MiniMax-H3はModular Diffusers経由のplain T2VAのみ、ComfyUIノードはnative FLUX.1のみ（Euler・CFG 1）です。

## 裏取り・注意点

- arXiv論文の要旨は特徴キャッシュメモリを従来のモジュール単位キャッシュ比で90〜99%削減すると述べ、公式READMEはモデル別の実行経路とComfyUIのFLUX.1対応を案内しています。記事にある数値は論文著者の実験報告として扱い、独立実測とは区別してください。記事の筆者は実機未検証と明記しており、環境を変えた場合の実用性・再現性は未確認です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事本文: https://make-profit.net/2026/12/14/genai-lab-196-liteca-memory-efficient-feature-caching-nycu-arxiv-2612-06318-cache-vram-90-99-pct-down-minimax-h3-19-56-to-0-39-gib-123-7s-to-41-0s-3-02x-flux-4-88x-test-time-correction-comfyui-node-fl/
論文: https://arxiv.org/abs/2612.06318
公式README: https://github.com/samynhn/LiteCa

## 変更履歴

- 2026-12-26: 初回登録
