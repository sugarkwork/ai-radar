---
name: "llama.cpp — SenseNova-Loop RDNA2 HIP最適化フォーク"
genre: "model-serving"
url: "https://github.com/dgalli1/llama.cpp"
repo: "dgalli1/llama.cpp"
stars: 1
forks: 0
open_issues: 0
size_kb: 426532
language: "unknown"
created: "2026-11-18"
updated: "2026-11-18"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 100
commit_cadence: "monthly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 本文に記載した事項。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/ai_hakase_/status/2123402409368056145"]
fetched_at: "2026-12-25T04:07:34.901579+00:00"
---

# llama.cpp — SenseNova-Loop RDNA2 HIP最適化フォーク

## 出来ること

- SenseNova-LoopのHIP推論向けにSinkhorn、ルーティング、残差マージを融合する。GGUFの重みは変更しない。作者のRX 6900 XT、Q4_K_Mでの測定では、tg128が6.0から40.5 tokens/s、pp128が556から758 tokens/s。全最適化時の平均KLダイバージェンスは0.001153、同一トップトークン率は98.28%。測定対象は1枚のGPUと1モデルファイルに限られる。

## 目的・背景

- OpenSenseNova/llama.cppのコミット24ea7bbを基点とするフォーク。作者はHIPでの演算融合やCPUへの処理移行の削減を目的としている。丸め誤差が生じる変更もある。

## 依存関係

- READMEのビルド例はROCm 10.1、HIP、amdclang++、CMakeを使用する。

## 実行条件

- 掲載ビルド例の対象はgfx1030。新しい演算の実装はCUDA/HIPとCPUに限定され、他のGPUバックエンドではCPUにフォールバックする。ルートカーネルは32レーンを前提とし、gfx8/gfx9では未確認。状態のインプレース更新には対象デバイス上のバッファ、単一シーケンス、ロールバック用スナップショットなし等の条件がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 対象フォークのソースを用意し、READMEのROCmビルド例でGGML_HIP=ON、AMDGPU_TARGETS=gfx1030、CMAKE_HIP_ARCHITECTURES=gfx1030を指定してCMakeを構成する。build-rocmをビルドし、llama-bench、llama-server、llama-cli、llama-perplexityを生成する。作者の比較条件はSenseNova-Loop-9B-Q4_K_M.gguf、-ngl 99 -fa on。診断用のLLAMA_MHC_ITER_CLAMPは精度低下が報告されているため、通常の比較では既定値を使う。

## 変更履歴

- 2026-12-25: 初回登録
