---
name: "Open Duck Mini v2"
genre: "other"
url: "https://github.com/apirrone/Open_Duck_Mini"
repo: "apirrone/Open_Duck_Mini"
license: "Apache-2.0"
stars: 4931
language: "Python"
created: "2024-05-16"
updated: "2026-01-31"
forks: 646
open_issues: 35
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 99787
archived: false
flags: ["unverified"]
risk_notes: "README記載のBOM総額「400ドル未満」は作者の見込みで、現在の部品価格や入手性は確認できていない。組立ガイドは未完成と記載され、シミュレーション準備資料は古いと注意されている。記載の実行コマンドはREADME上の手順であり、実用性・再現性は未確認。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/AKhomssi/status/2135354947847819281"]
fetched_at: "2026-12-22T23:33:06.991639+00:00"
---

# Open Duck Mini v2

## 出来ること

- READMEでは、DisneyのBDX Droidを小型化した高さ約42 cmのロボットを製作するプロジェクトとして紹介されている。CAD、部品表（BOM）、印刷・組立ガイドへの案内があり、MuJoCoでのシミュレーションや歩行ポリシー関連の資料もまとめられている。作者はシミュレーションから実機への進捗を紹介している。

## 目的・背景

- ロボット製作に関するリソースを集約する作業中のリポジトリ。READMEには未整理のスクリプトが多いと記載されている。

## 依存関係

- READMEにはリポジトリ全体の依存関係一覧がない。記載のポリシー実行例はMuJoCo関連スクリプトを使うが、必要なパッケージやバージョンはこのREADMEから確認できない。

## 実行条件

- READMEには、ポリシー実行例として `python v2_rl_walk_mujoco.py --onnx_model_path ~/BEST_WALK_ONNX_2.onnx` が記載されている。これはREADMEに掲載された手順であり、実行確認はしていない。オンボード実行用コードは別リポジトリ `Open_Duck_Mini_Runtime` にあると案内されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEに掲載された事前学習済みポリシーの実行例：

1. READMEから `BEST_WALK_ONNX_2.onnx` を取得する。
2. リポジトリ内で `python v2_rl_walk_mujoco.py --onnx_model_path ~/BEST_WALK_ONNX_2.onnx` を実行する。

必要な環境構築や依存パッケージはREADMEに示されていない。

## 変更履歴

- 2026-12-22: 初回登録
