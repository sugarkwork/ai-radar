---
name: "Abyss"
genre: "model-serving"
url: "https://github.com/zephel01/Abyss"
flags: ["unverified"]
risk_notes: "Cascade-3対応、量子化ファイル容量、必要VRAM、容量不足時の動作、モデル配布物のOpenMDW-1.1ライセンスは投稿者の記載。添付READMEではこれらのCascade-3固有情報を確認できず、独立した実用・再現性確認もない。README記載のMITはAbyssリポジトリのライセンスであり、投稿者が述べるモデル配布物のライセンスとは対象が異なる。"
repo: "zephel01/Abyss"
stars: 87
forks: 14
open_issues: 16
size_kb: 52678
language: "Cuda"
created: "2026-10-10"
updated: "2026-12-20"
archived: false
license: "MIT"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-21"
first_seen: "2026-12-21"
sources: ["https://x.com/zephel01_vc/status/2134572383327682948"]
fetched_at: "2026-12-21T04:00:09.832282+00:00"
---

# Abyss

## 出来ること

- Abyssは大規模MoEモデル向けのローカル推論エンジンで、VRAM・RAM・NVMe SSDにエキスパートを分散して読み込み、ブラウザチャットとOpenAI／Anthropic互換APIを提供するとREADMEに記載されています。投稿者はv1.3.283でNemotron-Labs Cascade-3-30B-A3Bにβ対応したと述べています。

## 目的・背景

- 投稿者の説明では、Cascade-3-30B-A3Bは1トークンあたり約3Bを有効化するMoEモデルで、Mamba-2、MoE、注意層を組み合わせた構造です。投稿者はエージェント的なコーディング用途を挙げています。

## 依存関係

- 投稿者の記載では、セットアップ時にzephel01/Nemotron-Labs-Cascade-3-30B-A3B-GGUFからGGUFを取得します。Abyss READMEは大規模MoE推論でNVMe SSD、RAM、GPU VRAMを使用すると説明しています。Cascade-3固有の追加依存関係は添付READMEで確認できません。

## 実行条件

- 投稿者の記載ではGPU 1枚で実行し、モデルファイル全体がそのGPUのVRAMに収まる必要があります。64Kコンテキスト時の目安はIQ4_NL／Q4_0で約21.8 GB、Q5_0で約25.5 GBです。READMEはLinux（x86_64、ARM64）とWindowsを掲げ、CUDA 13.x、ROCm 7（実験的）を示しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 投稿者の記載手順は `./setup-deepseek.sh --model cascade3` です。標準量子化はIQ4_NL（18.9 GB）で、`--quant Q4_0`（18.9 GB）または`--quant Q5_0`（22.6 GB）も指定できます。投稿者によれば、取得後にSHA-256を確認して準備し、VRAMに収まらない場合はダウンロード前に停止して収まるファイルを案内します。

## 変更履歴

- 2026-12-21: 初回登録
