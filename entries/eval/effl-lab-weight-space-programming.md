---
name: "Weight-Space Programming Doesn't Need Transformers"
genre: "eval"
url: "https://github.com/effl-lab/Weight-Space-Programming"
repo: "effl-lab/Weight-Space-Programming"
license: "MIT"
stars: 65
language: "Python"
created: "2026-11-17"
updated: "2026-11-21"
forks: 5
open_issues: 1
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 4
size_kb: 12928
archived: false
flags: ["unverified"]
risk_notes: "README記載の精度・速度などの結果は作者の報告で、独立実測ではありません。READMEに測定・分析・プロットコードはほぼ含まれず、記載どおりの再現性は未確認です。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/cutetoxicguy/status/2123733092720603588"]
fetched_at: "2026-12-25T20:04:11.388841+00:00"
---

# Weight-Space Programming Doesn't Need Transformers

## 出来ること

- LLMが重みを手書きしてモデルを構成するweight-space programming（WSP）の研究コード。ARCタスク用のモデル構築・実行・採点、サンドボックス、ベースライン、公開済みモデル例を含む。

## 目的・背景

- 勾配学習に代えて、LLMが記述した事実や規則をモデルの重みに割り当てる方法を調べる。READMEでは、10件のラベル付きARC例を使い、LLMが固定アーキテクチャの重みを記述する方法と、モデル自体を設計する方法を説明している。

## 依存関係

- 主環境はPython 3.11とrequirements.txtの固定パッケージ。writer実行にはClaude Code CLIとログイン済みプロファイルが必要。バブルラップ（bwrap）を使い、実行環境や追加依存は処理内容により異なる。

## 実行条件

- Linux 1台でリポジトリルートから実行し、WSP_DATA_ROOT、HF_HOME、WSP_VENVなどの環境変数を設定する。ARCデータセットを一度取得する。writer実行・通常のモデル採点はCPUで動くが、記載された一部モデルの開始準備にはGPUドライバー、編集済みLMの採点や一部ベースラインにはCUDA GPUが必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのUsageに従い、基本パスを環境変数に設定してからARCデータセットを取得する。例として `export WSP_DATA_ROOT=/path/to/wsp_data HF_HOME=/path/to/hf WSP_VENV=/path/to/venv` と `huggingface-cli download allenai/ai2_arc --repo-type dataset` が示されている。モデル開始準備やwriter実行は目的に応じてREADMEの各手順を選ぶ。

## 変更履歴

- 2026-12-25: 初回登録
