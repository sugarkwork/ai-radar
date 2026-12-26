---
name: "InfiniSplat"
genre: "3d-motion"
url: "https://github.com/zju3dv/InfiniSplat"
repo: "zju3dv/InfiniSplat"
language: "Python"
created: "2026-07-24"
updated: "2026-12-17"
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 42
size_kb: 455839
archived: false
flags: ["unverified"]
risk_notes: "READMEの取得内容は利用条件の登録手続き説明の途中で切れているため、登録フォームや追加条件の詳細は未確認。v1・v2・v3は依存関係と重みが異なり、各版の個別手順・実行条件はこのREADME抜粋だけでは確認できない。 GitHub APIでライセンスを確認できていません。"
stars: 843
forks: 55
open_issues: 3
license: "unknown"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/dextune/status/2124057730595860855"]
fetched_at: "2026-12-26T10:25:11.135414+00:00"
---

# InfiniSplat

## 出来ること

- InfiniSplatは画像からnovel-view rendering用の3D Gaussian sceneを再構成するリポジトリ。v1は単一のRGB画像（任意でLiDAR depthを使用）、v2はカメラ姿勢の有無を問わない複数画像、v3（SplatAnything）は任意のシーンの複数画像を入力として説明されている。READMEはv3について、物体・室内・街路・航空視点のシーン、複数カメラリグ、360°パノラマへの対応を記載している。

## 目的・背景

- READMEでは、v3のGaussian spacing normalizationにより、任意のシーンに対応する単一モデルを実現すると説明している。これはREADMEに記載された機能説明であり、独立した実機検証結果ではない。

## 依存関係

- READMEによると、各版は依存関係と重みが異なるため、版ごとに独立したPython環境を用意する。個別のパッケージやバージョンは、このREADME抜粋では確認できない。

## 実行条件

- READMEには、リポジトリをcloneし、選んだ版のディレクトリに移動して、その版のインストールガイドに従う手順がある。v3の案内先はInfiniSplat_v3/README.md。具体的なOS、ハードウェア、Python版、個別依存関係はこのREADME抜粋では確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の開始手順は `git clone https://github.com/zju3dv/InfiniSplat.git`、続けて `cd InfiniSplat/InfiniSplat_v3`。v2は `cd InfiniSplat_v2`、v1は `cd InfiniSplat_v1` とし、各版のインストールガイドに従う。

## 変更履歴

- 2026-12-26: 初回登録
