---
name: "PyRUA-Lean"
genre: "agent-framework"
url: "https://github.com/DAGroup-PKU/PyRUA-Lean"
flags: ["unverified"]
risk_notes: "元投稿のPyRUA-Dexに関する学習方式や実機での成果は、このリポジトリのREADMEだけでは独立に確認できない。PyRUA-Dex固有のセットアップ手順・実行条件もここでは確認できていない。"
repo: "DAGroup-PKU/PyRUA-Lean"
stars: 644
forks: 31
open_issues: 9
size_kb: 1112227
language: "Python"
created: "2026-09-25"
updated: "2026-12-28"
archived: false
license: "Apache-2.0"
commits_30d: 18
commits_90d: 47
commit_cadence: "weekly"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/cutetoxicguy/status/2126013117251703071"]
fetched_at: "2026-12-31T13:59:20.608518+00:00"
---

# PyRUA-Lean

## 出来ること

- 公式READMEによると、PyRUA-LeanはビジョンモデルがPythonを書いてロボットを制御するフレームワーク。Leanポリシーの実行、PyRUA-Coderの利用、独自のマルチモーダルモデル接続を案内している。PyRUA-Dexについては研究紹介と同リポジトリのdexブランチへのコードリンクがある。

## 目的・背景

- READMEは、LeanとCoderを一つのCLIで扱う目的を説明し、シミュレーションやロボット操作の手順を掲載している。PyRUA-Dexの研究紹介では、デモンストレーションなしで器用な両手操作をPythonプログラムとして学ぶ方式を述べているが、これはREADME内の研究紹介であり、独立実測としては確認していない。

## 依存関係

- READMEの基本インストール例はPython 3.10以上。Uniシミュレーション例はPython 3.11、MuJoCo描画バックエンド、`pyrualean[uni,robouse]`を指定している。Coderの実行例にはLIBEROとSAM3の準備が必要と記載されている。これらはREADME掲載の例に対する条件で、PyRUA-Dex固有の依存関係は確認できていない。

## 実行条件

- READMEは、`python -m pip install pyrualean`後に`pyrualean doctor`、`pyrualean list robots`、`pyrualean api`を実行する基本手順を掲載。Coderのプレビューは`pyrualean[coder]`を追加し、`pyrualean coder eval --bench libero --limit 2 --dry-run`を使う。PyRUA-Dexブランチの実行条件はREADMEから確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Python 3.10以上の新しい環境で`python -m pip install pyrualean`を実行し、続けて`pyrualean doctor`、`pyrualean list robots`、`pyrualean api`を実行する。これはREADME掲載のPyRUA-Lean基本確認手順。PyRUA-Dexの実行手順ではない。

## 変更履歴

- 2026-12-31: 初回登録
