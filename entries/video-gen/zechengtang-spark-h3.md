---
name: "Spark-H3"
genre: "video-gen"
url: "https://github.com/zechengtang/Spark-H3"
repo: "zechengtang/Spark-H3"
license: "Apache-2.0"
stars: 254
language: "Python"
created: "2026-09-15"
updated: "2026-12-28"
forks: 11
open_issues: 2
commits_30d: 28
commit_cadence: "daily"
commits_90d: 100
size_kb: 310686
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/mapte_fireball/status/2138424196451704917"]
fetched_at: "2026-12-31T20:03:37.099790+00:00"
---

# Spark-H3

## 出来ること

- READMEによると、Spark-H3はMiniMax-H3動画生成向けのブロックスパース注意機構と推論統合を提供する。類似トークンをブロックにまとめる処理と、末尾ブロック内のトークン重み付けを組み合わせる。Diffusers向けPython統合とComfyUI向けノードが案内されている。

## 目的・背景

- READMEは、類似トークンの再ブロック化によってスパース注意が関連性の高い相互作用を選べるようにし、末尾ブロックのキー・値要約でトークンごとの重みを調整すると説明している。

## 依存関係

- READMEのDiffusers手順では、上流MiniMax-H3の手順でパイプラインを準備し、互換性のあるPyTorch/CUDA環境にSparkをインストールする。ComfyUI版はComfyUI本体とモデル重みを別途用意する。

## 実行条件

- README記載のComfyUIスタンドアロンノード対応範囲は0.38.x–0.40.xおよび0.42.x–0.48.x。v0.2.1のCUDA 13.0 ZIPはLinuxまたはWindows x86_64向けで、GPUはSM86、SM89、SM120が案内されている。Diffusers側はSM80、SM86、SM89、SM120向け融合カーネルが利用可能と記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Diffusersでは互換性のあるMiniMax-H3環境を用意し、`python -m pip install -e '.[cuda]'` を実行する。パイプラインをロードした後、READMEの例のように `install_h3_spark_attn` でTransformerを囲み、推論を実行する。ComfyUIではv0.2.1の環境・GPUに合うZIPを取得して `ComfyUI/custom_nodes/` に展開し、ComfyUIのPythonで `install.py` を実行して再起動する。

## 変更履歴

- 2026-12-31: 初回登録
