---
name: "FreeToken"
genre: "model-serving"
url: "https://github.com/FlashML-org/FreeToken"
repo: "FlashML-org/FreeToken"
stars: 18127
forks: 1798
open_issues: 522
size_kb: 8268
language: "Python"
created: "2026-07-20"
updated: "2026-12-18"
archived: false
license: "Apache-2.0"
commits_30d: 81
commits_90d: 100
commit_cadence: "daily"
flags: []
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/ai_hakase_/status/2122284405435637882"]
fetched_at: "2026-12-21T21:35:16.070961+00:00"
---

# FreeToken

## 出来ること

- 公式READMEによると、FreeTokenは個人向けハードウェアでオープンウェイトのMoEモデルを実行するための推論サービングエンジン。READMEは、CPU・GPUの協調実行、専門家重みのキャッシュ、KVメモリの動的再割り当て、Anthropic/OpenAI互換API、NVIDIA RTX 30/40/50シリーズへの対応を機能として挙げている。性能や各モデル・構成での実用性は独立に確認していない。

## 目的・背景

- 公式READMEでは、GPU、CPU、ホストメモリ、インターコネクトをまとめて扱い、個人向けハードウェアで大規模MoEモデルをサービングすることを目的として説明している。

## 依存関係

- READMEのCLI手順ではuv（推奨）またはpipを使い、`freetoken[accel]`をインストールする。README記載の依存関係の詳細はこの範囲に限られる。

## 実行条件

- READMEはWindowsまたはLinux向けデスクトップアプリと、CLIでの利用を案内している。NVIDIA RTX 30/40/50シリーズをネイティブサポートすると記載しているが、必要なGPUメモリなどの具体的な条件はここに添付されたREADMEだけでは確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- CLIでは、README記載の手順として `uv pip install "freetoken[accel]"` を実行する。uvの代わりにpipを使える旨も記載されている。

## 変更履歴

- 2026-12-22: 初回登録
