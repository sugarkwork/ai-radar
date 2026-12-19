---
name: "GVHMR"
genre: "3d-motion"
url: "https://github.com/zju3dv/GVHMR"
repo: "zju3dv/GVHMR"
license: "unknown"
stars: 2408
language: "Jupyter Notebook"
created: "2024-09-04"
updated: "2026-12-14"
forks: 268
open_issues: 37
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 1
size_kb: 5630
archived: false
flags: ["unverified"]
risk_notes: "ライセンスは取得済みのリポジトリ情報でunknown。READMEにあるコマンドの実行や実用上の再現性は未確認。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-19"
first_seen: "2026-12-19"
sources: ["https://x.com/thegreatest_sv/status/2121991111648399669"]
fetched_at: "2026-12-19T12:24:59.385016+00:00"
---

# GVHMR

## 出来ること

- 公式READMEはGVHMRを「World-Grounded Human Motion Recovery via Gravity-View Coordinates」と説明し、デモ用動画を処理するコマンドを掲載しています。READMEの記述は作者側の説明であり、ここでは復元品質や性能を独立に検証していません。

## 目的・背景

- SIGGRAPH Asia 2024の研究プロジェクトとして紹介されています。READMEは、3DPW、RICH、EMDBの結果を再現するテスト手順も掲載しています。

## 依存関係

- READMEには詳細な依存関係の記載がなく、インストール手順はdocs/INSTALL.mdを参照するよう案内されています。

## 実行条件

- README掲載のデモ例はPythonから実行します。カメラが静止していると分かっている場合は`-s`でvisual odometryを省略できると説明されています。必要な環境や依存パッケージの詳細はREADMEだけでは確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのデモ例：`python tools/demo/demo.py --video=docs/example_video/tennis.mp4 -s`。フォルダー単位の推論例：`python tools/demo/demo_folder.py -f inputs/demo/folder_in -d outputs/demo/folder_out -s`。これはREADMEに記載された手順で、実行・再現性は未確認です。

## 変更履歴

- 2026-12-19: 初回登録
