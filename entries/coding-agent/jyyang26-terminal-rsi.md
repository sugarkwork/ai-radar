---
name: "Terminal-RSI"
genre: "coding-agent"
url: "https://github.com/jyyang26/Terminal-RSI"
repo: "jyyang26/Terminal-RSI"
stars: 82
forks: 18
open_issues: 1
size_kb: 11951
language: "Python"
created: "2026-10-13"
updated: "2026-10-25"
archived: false
license: "Apache-2.0"
commits_30d: 1
commits_90d: 26
commit_cadence: "monthly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/ai_hakase_/status/2119656988195844436"]
fetched_at: "2026-11-23T03:18:26.635683+00:00"
---

# Terminal-RSI

> 出典の確認日時: 2026-11-23 03:17 UTC ～ 2026-11-23 03:18 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- Recursive Self-Rewrite (RSR) と Recursive Policy-Refine (RPR) を交互に用いる、ターミナルエージェントの学習フレームワーク。READMEでは、RSRで別ハーネス上の成功を検証付き実行で学習データに取り込み、RPRで価値関数を調整してPPO更新を行う手法を説明している。TB-GAE、Family Dense Reward、Success-Prioritized Rewardなどの実装を含む。

## 目的・背景

- READMEは、保護された検証器を通過する実行環境を作る長期タスク学習の課題として、トークンと結果に関わる行動の時間差、教師あり更新後の価値のずれ、部分的な進捗と厳密な完了の報酬ずれを挙げている。

## 依存関係

- READMEによると、slimeを基盤とし、Megatronによる学習、SGLangによるロールアウト、Rayによる実行管理を利用する。CUDA版SGLangとMegatron-LMが必要とされ、HarborとGatedDeltaNet向けコンテキスト並列カーネルもエージェント実行に必要と記載されている。

## 実行条件

- README記載の導入方法は、slime Dockerイメージを使う方法と、conda/micromamba環境を構築する方法。バッジではPython 3.10+、インストール手順ではconda環境のPython 3.12、CUDA 12.9、PyTorchおよび固定バージョンのSGLangとMegatron-LMを示している。大規模モデルやGPUを用いる学習・評価の必要資源は、提示された資料だけでは特定できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のDocker手順は、slimerl/slime:latestを取得してGPU利用可能なコンテナを起動し、リポジトリをcloneして`pip install -e . --no-deps`を実行すること。学習レシピは`examples/terminal_rsi/`にある。

## 変更履歴

- 2026-12-05: 初回登録
