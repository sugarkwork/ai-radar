---
name: "vLLM Metal"
genre: "model-serving"
url: "https://github.com/vllm-project/vllm-metal"
repo: "vllm-project/vllm-metal"
license: "Apache-2.0"
stars: 2115
language: "Python"
created: "2025-12-12"
updated: "2026-12-24"
forks: 416
open_issues: 89
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 9125
archived: false
flags: ["unverified"]
risk_notes: "READMEのNews欄にある速度・性能の数値はプロジェクト側の報告であり、独立実測としては確認していない。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/hsianghui/status/2135828292796342395"]
fetched_at: "2026-12-24T07:45:57.437382+00:00"
---

# vLLM Metal

## 出来ること

- READMEによると、Apple Silicon Mac上でvLLMを実行するプラグインで、MLXを主要バックエンドとしてMLXとPyTorchを単一のlowering pathに統合する。READMEは、上流vLLMがAPIサーバー、スケジューラー、paged block managerを提供し、mlx_lmがモデル層を提供し、vllm-metalがrequest-aware attention pathを担うと説明している。

## 目的・背景

- Apple Silicon上でvLLMによるモデルサービングを可能にすることを目的とする。

## 依存関係

- READMEはMLXを主要な計算バックエンドとして挙げ、アーキテクチャ説明では上流vLLMとmlx_lmを構成要素としている。詳細な依存バージョンは添付READMEに記載されていない。

## 実行条件

- README記載の要件はApple Silicon搭載MacとmacOS 15（Sequoia）以降。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 安定版はHomebrewで導入する：`brew tap vllm-project/vllm-metal https://github.com/vllm-project/vllm-metal`、続けて`brew install vllm-project/vllm-metal/vllm-metal`。READMEは導入後、環境を有効化せずに`vllm`を実行できるとしている。開発版はREADME記載のcurlインストーラーとvenv有効化手順を参照。

## 変更履歴

- 2026-12-24: 初回登録
