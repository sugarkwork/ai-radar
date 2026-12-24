---
name: "Beyond Bitwidth: Deployment-Constrained Mixed-Precision Quantization for Multilingual LLM Inference on NVIDIA Blackwell"
genre: "article"
url: "https://arxiv.org/abs/2611.21974"
published: "2026-11-16"
flags: ["unverified"]
risk_notes: "著者報告の実験結果であり、独立した再現確認はない。著者によると最終チェックポイントは保存されておらず、bitwise再現性は未確認。評価はQwen3-8BとNVIDIA B200の条件に限られる。"
type: "article"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/CsIR_papers/status/2122999028275138696"]
fetched_at: "2026-12-24T01:43:44.691112+00:00"
---

# Beyond Bitwidth: Deployment-Constrained Mixed-Precision Quantization for Multilingual LLM Inference on NVIDIA Blackwell

## テーマ

- NVIDIA B200上のQwen3-8Bを対象に、低ビット量子化の配置可能性を、実行カーネル、重みロード時GPUメモリ、品質、推論レイテンシの条件を合わせて評価する研究。

## 著者の主張

- 著者は、NVFP4重み専用量子化とINT8保護を組み合わせ、16-bit活性化を使う構成が、未使用のFINAL-81評価セットで設定したゲートを通過したと報告する。報告値は重みロードメモリ5.917 GiB、韓国語teacher-correct retention 0.904、BF16比TPOT 0.939。これは著者の実験結果であり、INT8割当て単独の効果は特定されていない。記事の評価手順は、全融合線形モジュールのパック実行と重み型を確認し、実測メモリ、言語・タスク別品質、TPOTを事前設定した基準と照合するもの。

## 裏取り・注意点

- arXivの論文本文で、著者、公開日、実験条件、評価手順および結果を確認した。記事ではvLLM 0.29.0、PyTorch 2.11.0、transformers 5.16.1等を用いたと記載。著者は最終チェックポイントが保存されておらず、bitwise再構築の再現性は未確認と明記している。数値は記事中の著者報告であり、独立した実測ではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Hyojung Han, “Beyond Bitwidth: Deployment-Constrained Mixed-Precision Quantization for Multilingual LLM Inference on NVIDIA Blackwell,” arXiv:2611.21974, 2026-11-16。

## 変更履歴

- 2026-12-24: 初回登録
