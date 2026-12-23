---
name: "FuseSpec: Draft and Verify in Parallel with a Unified Model for Efficient Self-Speculative Decoding"
genre: "article"
url: "https://arxiv.org/abs/2612.37709"
published: "2026-12-22"
flags: ["unverified"]
risk_notes: "速度・追加パラメータ数の比較は論文著者が報告したSPEED-Bench上の結果で、独立した実測ではない。実用時の性能や再現性は未確認。"
type: "article"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/rS_alonewolf/status/2135668439968776385"]
fetched_at: "2026-12-23T14:42:52.780998+00:00"
---

# FuseSpec: Draft and Verify in Parallel with a Unified Model for Efficient Self-Speculative Decoding

## テーマ

- 補助の小型ドラフタを使わず、ターゲットLLMとLoRAアダプターで投機的デコードの提案と検証を並行させるFuseSpecを紹介する論文。

## 著者の主張

- 論文の著者は、ドラフト中の信頼度などから受理される長さを予測し、次ラウンドのドラフトを正確な検証と並行して進めると説明している。正確なターゲット検証で採用トークンを決め、ターゲット分布を保つとしている。論文の報告では、SPEED-Benchの8B〜27BモデルでDSpark比の平均デコード速度が30〜51%向上し、16K文脈では46〜79%向上、追加パラメータ数は34〜64%少ない。

## 裏取り・注意点

- arXiv論文には手法の説明とベンチマーク結果が掲載されている。速度・パラメータ数は著者による論文内の報告であり、独立検証や実運用での再現性は確認していない。arXivの掲載情報にはコード配布先や実行手順の記載を確認できず、ここでは論文の手法説明を紹介する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- FuseSpec論文（arXiv:2612.37709）。

## 変更履歴

- 2026-12-23: 初回登録
