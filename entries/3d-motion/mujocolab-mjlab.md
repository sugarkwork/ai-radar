---
name: "mjlab"
genre: "3d-motion"
url: "https://github.com/mujocolab/mjlab"
repo: "mujocolab/mjlab"
license: "Apache-2.0"
stars: 3580
language: "Python"
created: "2025-06-10"
updated: "2026-12-22"
forks: 641
open_issues: 74
commits_30d: 33
commit_cadence: "daily"
commits_90d: 100
size_kb: 117694
archived: false
flags: ["unverified"]
risk_notes: "学習にはNVIDIA GPUが必要。macOSは評価のみ対応。READMEの手順・機能説明に基づく登録で、実機での動作や再現性は独立確認していない。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/hsianghui/status/2131652729332441569"]
fetched_at: "2026-12-27T11:31:27.350708+00:00"
---

# mjlab

## 出来ること

- Isaac Labのmanager-based APIとMuJoCo Warpを組み合わせ、環境設計用の構成可能な部品とMuJoCoネイティブデータ構造への直接アクセスを提供する。Unitree G1の速度追従および参照モーション模倣の学習例がREADMEにある。

## 目的・背景

- GPUを使ったロボット学習のためのフレームワーク。READMEは、Isaac LabのAPI設計・抽象化を基盤にし、MuJoCo Warpを利用すると説明している。

## 依存関係

- READMEではMuJoCo WarpとIsaac Lab由来のAPI・ユーティリティを挙げている。追加の依存関係の詳細はここでは確認できない。

## 実行条件

- 学習にはNVIDIA GPUが必要。macOSは評価のみ対応とREADMEに記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ソースから試す場合、`git clone https://github.com/mujocolab/mjlab.git && cd mjlab` の後に `uv run demo`。インストールなしのデモ実行例は `uvx --from mjlab --refresh demo`。

## 変更履歴

- 2026-12-27: 初回登録
