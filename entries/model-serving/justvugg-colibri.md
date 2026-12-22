---
name: "colibri"
genre: "model-serving"
url: "https://github.com/JustVugg/colibri"
repo: "JustVugg/colibri"
stars: 57317
forks: 6922
open_issues: 318
size_kb: 71189
language: "C"
created: "2026-07-01"
updated: "2026-12-21"
archived: false
license: "Apache-2.0"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
flags: []
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/Manorgw/status/2134514801800094169"]
fetched_at: "2026-12-21T09:38:11.109687+00:00"
---

# colibri

## 出来ること

- MoE言語モデルのエキスパートを必要時にディスクから読み込んで実行する。CPU、Vulkan、CUDAに対応するとREADMEは説明している。GLM-5.2、Kimi K3、Qwen3.6などを掲載。ブラウザーのチャット、OpenAI・Anthropic形式の接続先、MCPサーバーも案内されている。

## 目的・背景

- 大規模MoEモデルがトークンごとに一部のパラメーターを使う性質を利用し、使用する部分をRAMに保持して残りをディスクから読む設計。READMEにはGLM-5.2のint4 CPU実行例として常駐9.9 GBが示されている。全モデルや全環境での必要メモリを示す値ではない。

## 依存関係

- READMEのLinux手順ではgit、python3、build-essentialを使用する。macOSではXcode Command Line ToolsとHomebrew経由のlibomp、git、pythonを案内。WindowsではPythonがなければセットアップがインストールを提案する。GPU向けビルドではVulkanまたはCUDAの環境が関係する。

## 実行条件

- READMEは最低8 GBのRAM、最小モデル用に22 GBの空きディスク、インターネット接続を要求している。16 GB以上のRAMを推奨し、GPUは任意。モデルに応じて追加の容量が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- WindowsではリポジトリをZIPで取得・展開し、START-HERE.batを起動する。Linuxでは `sudo apt install git python3 build-essential`、`git clone https://github.com/JustVugg/colibri`、`cd colibri`、`./start-here.sh` の順に実行する。セットアップでモデルを選択する。macOS手順はREADMEのGet started in one stepを参照。

## 変更履歴

- 2026-12-22: 初回登録
