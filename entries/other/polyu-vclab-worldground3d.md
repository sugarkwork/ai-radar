---
name: "WorldGround3D"
genre: "other"
url: "https://github.com/PolyU-VCLab/WorldGround3D"
flags: ["unverified"]
risk_notes: "README本文で確認できる範囲に推論の具体的なセットアップ手順は含まれていないため、依存関係や実行条件の詳細は不明。READMEはコードをApache-2.0、モデルをApache-2.0と表示しているが、モデル利用条件の詳細は確認できていない。"
repo: "PolyU-VCLab/WorldGround3D"
stars: 35
forks: 2
open_issues: 0
size_kb: 3154
language: "Python"
created: "2026-07-19"
updated: "2026-12-08"
archived: false
license: "Apache-2.0"
commits_30d: 6
commits_90d: 6
commit_cadence: "weekly"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/cutetoxicguy/status/2131554630048030821"]
fetched_at: "2026-12-27T14:48:19.185994+00:00"
---

# WorldGround3D

## 出来ること

- 公式READMEによると、単一のRGB画像とカテゴリ名、画像上の点、2Dボックス、または参照・推論クエリを入力し、該当する対象物の集合をメトリック3Dボックスで返す。対象数は0件・1件・複数件に対応すると説明されている。作者側の説明であり、ここでは独立した実機検証をしていない。

## 目的・背景

- READMEでは、カテゴリ検出、点や2Dボックスを使う検出、参照表現による3Dグラウンディングが別々のタスクや領域に分かれていることを背景として挙げ、複数種のプロンプトとカメラ条件を一つのモデルで扱うことを目標としている。

## 依存関係

- READMEの冒頭にはPython 3.11以上と表示されている。その他の依存関係は、提供されたREADME本文の範囲では確認できない。

## 実行条件

- READMEは単一のRGB画像を入力とし、較正済み・未較正のカメラに対応すると説明している。モデルの実行に必要なハードウェア、追加ソフトウェア、具体的なインストール条件は提供された本文の範囲では確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README本文で確認できる範囲には、インストールや推論実行の具体的なコマンドは記載されていない。リポジトリにはInference文書へのリンクがあるが、その文書の内容は今回確認していない。

## 変更履歴

- 2026-12-27: 初回登録
