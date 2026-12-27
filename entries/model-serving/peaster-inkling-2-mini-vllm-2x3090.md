---
name: "Inkling 2 Mini を RTX 3090×2 / NVLink で動かす vLLM 構成"
genre: "model-serving"
url: "https://github.com/peaster/inkling-2-mini-vllm-2x3090"
repo: "peaster/inkling-2-mini-vllm-2x3090"
license: "Apache-2.0"
stars: 12
language: "Python"
created: "2026-11-22"
updated: "2026-11-29"
forks: 1
open_issues: 0
commits_30d: 5
commit_cadence: "weekly"
commits_90d: 14
size_kb: 1654
archived: false
flags: ["unverified"]
risk_notes: "性能値はREADMEに記載された作者の測定報告で、独立実測ではありません。READMEはRTX 3090×2・NVLink構成を基準としており、他のsm_86カードやNVLinkなしの構成はこの設定で未検証としています。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/mapte_fireball/status/2124428813019095116"]
fetched_at: "2026-12-27T00:00:35.987740+00:00"
---

# Inkling 2 Mini を RTX 3090×2 / NVLink で動かす vLLM 構成

## 出来ること

- Inkling 2 MiniをAmpere世代GPUで動かすため、公式vLLM DockerイメージにAmpere対応を加えた構成を提供します。READMEではRTX 3090×2・NVLinkでの設定を示し、vLLMのAPIサーバーとして起動する手順を掲載しています。

## 目的・背景

- READMEによると、vLLMはInkling 2 MiniをAmpereカード上で標準状態では実行できないため、作者が公式イメージにパッチを加え、速度を調整した構成です。

## 依存関係

- Docker、NVIDIA Container Toolkit、CUDA 13対応ドライバーが必要です。README記載の検証環境はドライバー620.73.04、Docker 29.10、Compose 5.8、NVIDIA Container Toolkit 1.20.1。ビルド時にベースイメージを取得し、wheelのダウンロードとCUDA拡張のコンパイルを行います。

## 実行条件

- README記載の要件は、24GBのsm_86 GPU 2枚と合計46GBのディスク空き容量（イメージ26GB、チェックポイント20GB）。数値の測定対象はNVLink接続のRTX 3090×2です。チェックポイントは事前にHugging Face CLIで取得する必要があります。APIはポート8000で起動し、README記載の既定設定では認証キーがありません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `git clone https://github.com/peaster/inkling-2-mini-vllm-2x3090`で取得し、リポジトリに移動して`hf download thinkingmachines/Inkling-2-Mini`を実行。続けて`docker compose build`、`docker compose up -d`で起動し、`docker compose logs -f`で`Application startup complete`を確認します。

## 変更履歴

- 2026-12-27: 初回登録
