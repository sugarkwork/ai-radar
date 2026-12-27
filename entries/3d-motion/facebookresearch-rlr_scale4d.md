---
name: "SCALE4D"
genre: "3d-motion"
url: "https://github.com/facebookresearch/rlr_scale4d"
repo: "facebookresearch/rlr_scale4d"
license: "unknown"
stars: 29
language: "unknown"
created: "2026-11-16"
updated: "2026-12-18"
forks: 0
open_issues: 1
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 3
size_kb: 859138
archived: false
flags: ["unverified"]
risk_notes: "コードとモデル重みはREADME記載時点で未公開（最終法務確認中）。READMEには公開時期の見込みが書かれているが、現在の公開状況はこの資料だけでは確認できない。大部分はCC-BY-NC 4.0とされるが、利用条件の詳細はLICENSEを参照。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/cutetoxicguy/status/2131584842030621151"]
fetched_at: "2026-12-27T13:21:02.950194+00:00"
---

# SCALE4D

## 出来ること

- 単眼または複数視点動画から、メートル単位の3D形状と動きを予測する研究モデル。ソース動画の画素位置と対象時刻を指定して、その点の3D位置を問い合わせる方式を説明している。時刻を変えて軌跡を得たり、1フレーム内の画素を問い合わせて深度マップや点群を得たりできるとREADMEに記載。

## 目的・背景

- READMEによると、身体化知覚に必要なメートル尺度の3D形状と動きを扱い、同期した複数視点と校正済みカメラ情報を利用できる統合feedforwardモデルを目指す。

## 依存関係

- READMEではVideoMAE V2とthree.jsについて別ライセンスを記載しているが、実行時依存関係の一覧は示されていない。

## 実行条件

- README記載時点ではコードとモデル重みは最終法務確認中で未公開。実行環境、OS、必要GPU、依存パッケージの条件はREADMEに記載がない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEに実行手順は掲載されていない。プロジェクトページ、技術レポート、デモへのリンクがある。

## 変更履歴

- 2026-12-27: 初回登録
