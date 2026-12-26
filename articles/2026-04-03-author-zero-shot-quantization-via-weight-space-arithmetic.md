---
name: "Zero-Shot Quantization via Weight-Space Arithmetic"
genre: "article"
url: "https://arxiv.org/abs/2604.03420"
published: "2026-04-03"
flags: ["unverified"]
risk_notes: "論文は実験を複数seedで反復しておらず、誤差範囲や統計的有意性を報告していないと明記している。READMEによると評価出力はリポジトリに含まれず、実行時に生成する。独立した再現・実用性能は未確認。"
type: "article"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/ai_hakase_/status/2132658406884290782"]
fetched_at: "2026-12-26T12:14:52.690751+00:00"
---

# Zero-Shot Quantization via Weight-Space Arithmetic

## テーマ

- Post-training quantization（PTQ）で低ビット化したモデルの性能低下を、別タスクで得た量子化対応学習（QAT）の重み差分を使って緩和する手法。

## 著者の主張

- 著者らは、同一のdonorタスクにおけるQAT済み重みと全精度重みの差を quantization vector（QV）と定義し、receiverタスクの全精度チェックポイントへ加える方法を提案している。論文の要旨では、3-bit設定でPTQ後Top-1精度が最大60ポイント改善した例、複数の視覚・言語モデルと30超のタスクでの評価を報告している。これらは著者らの実験報告であり、独立実測ではない。

## 裏取り・注意点

- 論文本文には、QVの定義、receiverへの適用式、実験設定および結果が記載されている。著者の公式リポジトリREADMEは、QV = QAT_D − FP_D、patched = FP_receiver + lambda × QV_donor と説明し、Python 3.11とuvを使う実行環境・手順を掲載している。READMEでは評価出力は含まれず、実験パイプラインで生成するとしている。論文のチェックリストでは複数seedによる誤差棒・統計検定を報告していないと説明されている。実機での再現性・実用効果は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 論文（arXiv:2604.03420v4、2026-11-05改訂）: https://arxiv.org/abs/2604.03420
論文本文: https://arxiv.org/html/2604.03420
著者の公式コードREADME: https://github.com/gladia-research-group/qat-transfer

## 変更履歴

- 2026-12-26: 初回登録
