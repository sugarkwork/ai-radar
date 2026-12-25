---
name: "OpenFrontier-10K"
genre: "other"
url: "https://github.com/ProjectAI00/OpenFrontier-10K"
repo: "ProjectAI00/OpenFrontier-10K"
license: "MIT"
stars: 39
language: "unknown"
created: "2026-12-23"
updated: "2026-12-24"
forks: 9
open_issues: 0
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 3
size_kb: 7
archived: false
flags: ["unverified"]
risk_notes: "READMEには検証済み件数、推論軌跡の割合、ベンチマーク汚染除去、学習後の性能改善などの主張があるが、この資料だけでは独立に検証できない。READMEはデータセット本体をHugging Face上で案内しているため、GitHubリポジトリだけではデータ取得・利用条件の全容を確認できない。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/NFT_Chen/status/2136366600790196601"]
fetched_at: "2026-12-25T18:31:52.285691+00:00"
---

# OpenFrontier-10K

## 出来ること

- READMEでは、デフォルト設定の10,051件をSFTおよびon-policy distillation向け、`preferences_clean`の642組をDPO系の選好学習向け、`rollouts`の2,084件をGRPO/RLVR/RLOO向けとして案内している。各データの件数・検証状況・学習効果はREADMEの説明であり、独立した実測としては確認していない。

## 目的・背景

- オープンウェイトの小規模AIモデルの研究・事後学習と、技術分野の推論・検証・棄却例を調べるためのデータセットとして説明されている。

## 依存関係

- READMEのクイックスタートはPythonの`datasets`ライブラリを使う。TRL、Unsloth、Axolotl、LLaMA-Factoryとの利用にも言及されているが、各ツールのバージョンや追加依存関係はREADMEに記載がない。

## 実行条件

- READMEにはPython実行環境や必要なバージョン、ハードウェア要件の指定がない。データセットはHugging Face上に案内されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `from datasets import load_dataset`を実行し、主データは`load_dataset("aimar00/OpenFrontier-10K", split="train")`、DPO用は第2引数に`"preferences_clean"`、RL/GRPO用は`"rollouts"`を指定して読み込む。

## 変更履歴

- 2026-12-25: 初回登録
