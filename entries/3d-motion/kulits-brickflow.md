---
name: "BrickFlow"
genre: "3d-motion"
url: "https://github.com/kulits/BrickFlow"
flags: ["unverified"]
risk_notes: "隠れた部品を含む全配置の正確性は未確認。100万件ではなく1億件という記述はPT学習用データの件数を指す。"
repo: "kulits/BrickFlow"
stars: 22
forks: 5
open_issues: 0
size_kb: 4778
language: "Rust"
created: "2026-11-13"
updated: "2026-11-16"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 2
commit_cadence: "stale"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/Machinedelusion/status/2122896830564274431"]
fetched_at: "2026-12-23T12:08:56.116842+00:00"
---

# BrickFlow

## 出来ること

- 部品IDと色を入力し、各部品の姿勢を生成する。画像条件付きモデルも用意され、LDraw形式に出力できる。接続性や衝突を評価する機能がある。

## 目的・背景

- 接続性を利用してブロック構造を復元する研究実装。PTモデルは手続き生成された構造で事前学習し、ICモデルは画像条件付きで微調整されている。

## 依存関係

- READMEではpipパッケージ、BrickNetのデータ、モデル重みを使用する。ICモデルには利用規約への同意とHugging Face認証が必要なDINOv3を使用する。

## 実行条件

- 標準fetchはPT用ファイル3.81 GiBとコライダー191 MiBを取得する。IC用重みは追加で2.48 GiB。保存先はBRICKNET_DATAで変更できる。OSとハードウェアの最低要件はREADMEでは不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `pip install brick-flow`
2. `python -m brickflow fetch`
3. `python -m brickflow sample weights/pt-l.pt val/procbrick --samples 100 --guidance --out pt-l`
画像を使う場合はIC用重みを取得し、同名の画像と部品・色を列挙したLDrawファイルを用意する。

## 変更履歴

- 2026-12-23: 初回登録
