---
name: "Atomic Engine"
genre: "model-serving"
url: "https://github.com/AtomicBot-ai/atomic-engine"
repo: "AtomicBot-ai/atomic-engine"
license: "MIT"
stars: 535
language: "C++"
created: "2026-03-26"
updated: "2026-11-23"
forks: 64
open_issues: 26
commits_30d: 10
commit_cadence: "weekly"
commits_90d: 100
size_kb: 460868
archived: false
flags: ["unverified"]
risk_notes: "READMEの性能・一致性・メモリ上限に関する数値は配布者による特定構成での報告。独立した実機検証はしていない。README抜粋だけでは対応言語の記載を確認できない。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/atomic_chat_hq/status/2124953436055564594"]
fetched_at: "2026-11-24T02:35:20.824900+00:00"
---

# Atomic Engine

> 出典の確認日時: 2026-11-24 02:34 UTC ～ 2026-11-24 02:35 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- llama.cppを基盤とする推論エンジン。MoEのエキスパートをSSDからストリーミングし、モデル、状態、計算、エキスパートのバッファを共有メモリ予算で管理する。READMEはApple SiliconのMetal構成とCUDAサーバー構成を案内し、Inkling 2 Miniの起動例やベンチマーク手順を掲載している。

## 目的・背景

- 開発中のエンジンとして、明示的な実行時予備領域を含むメモリ予算で推論を行うことを目指す。READMEは、特定のApple M4 Max構成での評価と、測定したモデル・設定に限るという適用範囲を説明している。

## 依存関係

- README記載のInklingベンチマークはMetal版サーバー、指定されたGGUFモデルとAtomicChat DSparkドラフトを使用する。PNG出力にはPillow 10.1以上が必要。

## 実行条件

- READMEのInkling Metal手順はApple Silicon向け。モデルとドラフトの取得、Metalサーバーのビルドを前提とする。記載のメモリ予算・速度・出力一致の結果は指定されたモデル、量子化、設定、Apple M4 Maxでの報告に限られる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの案内に従い、AtomicChat/Inkling-2-Mini-GGUFの指定revisionからdspark-Inkling-2-Mini-Q8_0.ggufをダウンロードし、リポジトリ直下でMetalサーバーをビルドする。README掲載のllama-serverコマンドにターゲットGGUFとドラフトGGUFを指定して起動する。ベンチマークは必要なGGUFを配置後、python3 tools/expert-source/bench-inkling-metal.py を実行する。

## 変更履歴

- 2026-12-05: 初回登録
