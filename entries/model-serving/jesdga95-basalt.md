---
name: "Basalt"
genre: "model-serving"
url: "https://github.com/jesdga95/basalt"
repo: "jesdga95/basalt"
license: "MIT"
stars: 7609
language: "C++"
created: "2026-10-06"
updated: "2026-12-16"
forks: 1250
open_issues: 553
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 54629
archived: false
flags: []
type: "repo"
added: "2026-12-16"
first_seen: "2026-12-16"
risk_notes: ""
sources: ["https://x.com/AKhomssi/status/2132721818696032572"]
fetched_at: "2026-12-16T15:30:49.751219+00:00"
---

# Basalt

## 出来ること

- READMEによると、複数の大規模言語モデルをNVIDIA Blackwell GPU上でローカル推論でき、OpenAIおよびAnthropic API形式のサーバーを利用できます。

## 目的・背景

- READMEでは、VRAMに収まらないMoEモデルのエキスパートをシステムRAMに置いて実行できること、追加GPUを任意で利用できることを説明しています。

## 依存関係

- NVIDIA R580以降のドライバーとCUDA 13 ToolkitまたはcuBLASが必要です。ビルドする場合は、LinuxでCMake 3.30以降、Ninja、GCC 13以降、WindowsでVisual Studio 2022以降とC++ワークロードが必要です。

## 実行条件

- README記載の対象は、Blackwell GPU搭載のLinux x86-64またはWindows 10 1903以降のx64環境、DGX Spark等のLinux Arm64環境、またはRTX SparkラップトップのWindows on Arm環境です。モデルのエキスパートをVRAMに載せられない場合は、それらを保持する十分なシステムRAMも必要です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順では、GitHub Releasesのアーカイブを展開して`uv sync`を実行するか、ソースをcloneして`cmake --workflow --preset release`を実行します。モデルパックを取得して`basalt_config.json`を用意した後、`bin/basalt serve --config basalt_config.json`でサーバーを起動します。

## 変更履歴

- 2026-12-16: 初回登録
