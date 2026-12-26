---
name: "Project Chrono"
genre: "3d-motion"
url: "https://github.com/projectchrono/chrono"
repo: "projectchrono/chrono"
license: "BSD-3-Clause"
stars: 3245
language: "C++"
created: "2013-09-03"
updated: "2026-12-26"
forks: 670
open_issues: 17
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 1027974
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/0xclayo/status/2136571577240088752"]
fetched_at: "2026-12-26T20:14:36.559189+00:00"
---

# Project Chrono

## 出来ること

- 剛体・柔軟体の多体力学、粒状体力学、流体構造連成、車両・ロボットのシミュレーションを扱う。カメラ、LiDAR、GPS、IMU、SPADなどのセンサー機能や、実行時可視化、外部ソルバー連携、並列計算向けのオプションモジュールもREADMEに記載されている。

## 目的・背景

- 研究・産業・政府機関の科学技術・工学用途向けに、モデリング、シミュレーション、可視化の基盤を提供する。READMEでは、マルチボディ力学、有限要素解析、粒状体力学、流体構造連成、車両シミュレーション、ロボティクスなどでの利用を挙げている。

## 依存関係

- ビルドシステムはCMake。任意モジュールは外部線形ソルバーや並列計算機能などを提供する。個別の必須依存パッケージ一覧は添付READMEに記載されていない。

## 実行条件

- ほぼ全体がC++で実装され、PythonとC#のAPIも提供。Linux、Windows、macOSで各種コンパイラーを用いてテストしているとREADMEにある。詳細なビルド手順はREADMEから案内される公式インストールガイドを参照。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の公式ビルド・インストールガイド（https://api.projectchrono.org/install_guides.html）を参照してビルド環境を設定する。Claudeなどのコーディングエージェントを使う場合は、リポジトリのAGENTS.mdに開発・利用者向けの作業手順がある。

## 変更履歴

- 2026-12-26: 初回登録
