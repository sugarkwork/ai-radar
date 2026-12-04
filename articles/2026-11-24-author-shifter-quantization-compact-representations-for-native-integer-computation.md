---
name: "Shifter Quantization: Compact Representations for Native Integer Computation"
genre: "article"
url: "https://arxiv.org/abs/2611.33080"
published: "2026-11-24"
flags: ["unverified"]
risk_notes: "速度・KL値は論文著者によるベンチマーク報告で、独立した再現結果は確認していない。比較値はモデル、量子化形式、プロンプト長、GPU、ベースラインが異なる条件を含むため、他の環境での性能を保証しない。"
type: "article"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/rS_alonewolf/status/2126925877581865262"]
fetched_at: "2026-11-30T04:35:41.531766+00:00"
---

# Shifter Quantization: Compact Representations for Native Integer Computation

## テーマ

- 低ビット量子化で量子化重みをグループ化すると、GPUの整数行列演算を全内積にまたがって効率よく使いにくくなるという課題に対し、共有ビットを付加・シフトして整数オペランドを再構成するShifter Quantization（SQ）を提案する論文。INT4カーネル向けの派生形式Shifter Integer（SHI）も扱う。

## 著者の主張

- 著者は、2-bitではQ2_Kチェックポイントを使った4,096トークンprefillでllama.cpp比2.71～3.77倍、4-bitではテストしたモデル・プロンプトでNInfer比1.43～2.47倍、8-bitではvLLMオンラインFP8比でbatch-one prefill throughputが27.4%高く、WikiText-2 KLが72.7%低いと報告している。これらは著者の実験報告であり、独立実測ではない。

## 裏取り・注意点

- arXivの要旨と著者の公開リポジトリで、手法の概要と比較値を確認した。リポジトリはLinux上のNVIDIA GPUによる単一GPU・テキスト生成を対象としており、対応GPUはcompute capability 8.0以上、SQ/SHI形式のGGUFチェックポイントには互換readerが必要と説明している。比較条件はビット幅により異なり、4-bitは7,680トークン、2-bitと8-bitは4,096トークンのpromptを使用。実機での動作や独立再現は確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 論文（arXiv）: https://arxiv.org/abs/2611.33080
著者の実装・ベンチマーク・利用要件: https://github.com/yufenghuang/shifter

## 変更履歴

- 2026-12-04: 初回登録
