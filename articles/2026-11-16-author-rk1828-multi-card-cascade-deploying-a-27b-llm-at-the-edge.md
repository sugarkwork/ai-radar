---
name: "RK1828 Multi-Card Cascade: Deploying a 27B LLM at the Edge"
genre: "article"
url: "https://community.t-firefly.com/en/eco-software/rk1828-27b"
published: "2026-11-16"
flags: ["unverified"]
risk_notes: "性能値は記事がRockchip公式テストとして掲載した値で、ここでは独立再測定していない。記事に示す構成・数値の実用環境での再現性は未確認。"
type: "article"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/crazyMLguy/status/2136697682144182617"]
fetched_at: "2026-12-26T14:33:41.714833+00:00"
---

# RK1828 Multi-Card Cascade: Deploying a 27B LLM at the Edge

## テーマ

- RK1828 NPUカードを複数枚カスケード接続し、層単位のパイプライン並列処理で大規模LLMをエッジ環境に配置する構成。

## 著者の主張

- Firefly-Devの記事は、モデルを連続するdecoder層のセグメントに分割してカードに配置し、隠れ状態を次段へ渡す方式を説明する。Qwen3.5-9Bの2枚構成例では32層を19層と13層に分け、記事によればRKNN3-Toolkitが量子化後の重みとメモリ使用量を考慮して分割を決める。長い入力のprefillはバケットに分けて各段のキューを並行稼働させ、decodeは1トークンずつ段を通るため逐次的になる、と解説している。

記事掲載のRockchip公式テスト値では、RK3588ホスト、RK1828 SO-DIMM、W4A16量子化、出力128トークンの条件で、Qwen3.8-27B・4枚・PCIe・4K入力はprefill 592.1 tokens/s、decode 13.02 tokens/s。8K入力の同構成の平均システム電力は57.8 W、ピーク119 Wと記載されている。記事はPCIe、PCIeスイッチ、USB3.0ハブの接続方法と、RK3588/RK3576等のARM64環境およびWindows x86ホストにも触れている。

## 裏取り・注意点

- ここに記した構成、手順、対応ホスト、数値はFirefly Community記事の記述に基づく。記事は性能・電力値をRockchip公式テストと説明しているが、この記事以外の試験資料や独立測定による照合は行っていない。特定の実機での動作、再現性、モデルの品質は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [Firefly Community: RK1828 Multi-Card Cascade: Deploying a 27B LLM at the Edge](https://community.t-firefly.com/en/eco-software/rk1828-27b)

## 変更履歴

- 2026-12-26: 初回登録
