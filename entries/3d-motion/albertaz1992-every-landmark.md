---
name: "EveryLandmark"
genre: "3d-motion"
url: "https://github.com/AlbertAZ1992/every-landmark"
repo: "AlbertAZ1992/every-landmark"
license: "unknown"
stars: 14
language: "JavaScript"
created: "2026-12-31"
updated: "2027-01-01"
forks: 7
open_issues: 3
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 34107
archived: false
flags: ["unverified"]
risk_notes: "READMEの説明に基づく登録。独立した実機動作・品質検証は未実施。リポジトリのライセンスはGitHub API上でunknown。素材利用条件の詳細はREADME内のRights資料を未確認のため不明。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/dextune/status/2138938282914304280"]
fetched_at: "2027-01-01T13:08:33.504989+00:00"
---

# EveryLandmark

## 出来ること

- 都市ランドマークのnear.glbとfar.glbを提供し、メートル単位・Y-up・共通原点で利用できるとREADMEに記載。Blenderを含む複数環境への取り込みを案内している。編集可能な手続き的レシピから形状やマテリアルを変更し、両LODを再構築できる。README掲載のTower Bridge例ではnearが9,740三角形、farが2,492三角形で、塔と上部歩道を残すと説明されている。

## 目的・背景

- 都市のランドマークを既存ライブラリから確認し、資料を調べて編集可能な低ポリゴン3Dモデルを作るためのAIスキルとモデル群。READMEは権利確認済みの公開ワークフローを掲げているが、個々のモデルの権利条件は別途確認が必要。

## 依存関係

- モデルの利用についてREADMEはGLBをThree.js、MapLibre、Cesium、Unity、Blender、WebGLに取り込めると記載。レシピのコンパイルにはNode.js 22の依存関係なしコンパイラと記載。AIスキルのインストールはGitとNode.js 22.20以上が必要とされる。

## 実行条件

- スキルはClaude Code、Codex、Cursor向けとして案内され、インストール後に対象フォルダで新しいセッションを開始する手順。モデル自体はGLB形式で配布される。README記載の条件であり、独立した実行確認はしていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリを取得し、READMEの案内に従って `npx skills add AlbertAZ1992/every-landmark --skill everylandmark` を実行。エージェントとProjectを選び、新しいセッションを開始する。既存モデルの確認、ランドマーク調査、編集可能なレシピ作成、near.glb/far.glbのコンパイルを行う。配布モデルだけを使う場合はREADMEのmodels.zipを取得してGLBを利用する。

## 変更履歴

- 2027-01-01: 初回登録
