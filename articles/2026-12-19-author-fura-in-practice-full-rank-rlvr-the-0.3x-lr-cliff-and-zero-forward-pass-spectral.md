---
name: "FuRA in Practice: Full-Rank RLVR, the 0.3x LR Cliff, and Zero-Forward-Pass Spectral Metrics"
genre: "article"
url: "https://dissecting-ai.dev/writing/fura-hands-on-rlvr-and-spectral-metrics"
published: "2026-12-19"
flags: ["unverified"]
risk_notes: "著者報告の結果。実用・再現性は独立に確認していない。"
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/ai_hakase_/status/2135211732985369073"]
fetched_at: "2026-12-22T13:00:56.269614+00:00"
---

# FuRA in Practice: Full-Rank RLVR, the 0.3x LR Cliff, and Zero-Forward-Pass Spectral Metrics

## テーマ

- FuRAをRLVRに組み込み、追加のforward passなしで重みの変化を監視する方法。ブロック単位のSVDでLを固定し、SとRを学習する。分散実行時はrank 0から初期値を配信し、推論エンジンには重み差分を統合する手順を掲載。

## 著者の主張

- 著者はBF16のQwen4-35B-A3Bで14回のFuRA実験を行ったと報告。通常のLoRA学習率の0.3～0.5倍から始め、KLとスペクトル指標を併用することを推奨している。厳しい長さペナルティ条件ではAIME25 pass@16がFuRA 66.67%、LoRA 46.67%だったとしている。

## 裏取り・注意点

- 記事には4組の比較、学習率による不安定化、PyTorchヘルパーがある。学習用4,000プロンプトはPythonコード3,200件と数学800件。著者はpytestによる参照解答の検査と評価データとの重複除去を説明している。低努力の一部評価ではLoRAが優位で、長期学習ではFuRAにも過学習が報告されている。記事の実験結果と指標計算の性能は著者報告であり、独立実測は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Marek Barák, Dissecting AI, 2026-12-19。記事内にFuRA原論文（https://arxiv.org/abs/2605.22869）への参照がある。比較表、実験設定、コードは対象記事に掲載。

## 変更履歴

- 2026-12-22: 初回登録
