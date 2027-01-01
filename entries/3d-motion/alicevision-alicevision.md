---
name: "AliceVision"
genre: "3d-motion"
url: "https://github.com/alicevision/AliceVision"
repo: "alicevision/AliceVision"
license: "unknown"
language: "C++"
created: "2014-12-30"
updated: "2027-01-01"
open_issues: 39
commit_cadence: "daily"
archived: false
flags: ["unverified"]
risk_notes: "READMEにはOS、具体的な実行条件や依存パッケージの詳細、対応言語の記載がない。ビルド手順はINSTALL.md参照とされているが、今回の入力には含まれず未確認。 GitHub APIでライセンスを確認できていません。"
stars: 3571
forks: 875
size_kb: 61631
commits_30d: 100
commits_90d: 100
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/AKhomssi/status/2137614306455810516"]
fetched_at: "2027-01-01T22:24:09.764006+00:00"
---

# AliceVision

## 出来ること

- 写真または動画の集合からシーンの形状を推定するフォトグラメトリ用のコンピュータビジョン基盤。3D再構成とカメラトラッキングのアルゴリズムを提供する。

## 目的・背景

- READMEでは、テスト・分析・再利用が可能なコンピュータビジョンアルゴリズムの基盤を提供することを目的としている。

## 依存関係

- READMEによると、パイプラインの実行にはMeshroomを使用する。MeshroomのUIはQtとPySideに依存する一方、MeshroomのエンジンとコマンドラインはQtに依存しない。AliceVision単体の依存関係の詳細はREADMEに記載なし。

## 実行条件

- ソースコードは `git clone --recursive git://github.com/alicevision/AliceVision` で取得し、ビルド方法はINSTALL.mdを参照するよう案内されている。具体的なOS、ハードウェア要件、ビルド手順は今回確認したREADMEに記載なし。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの案内では、Meshroomを使ってAliceVisionパイプラインを起動する。MeshroomのUIまたはコマンドラインから再構成を実行でき、Pythonスクリプトによるカスタマイズや自動化も可能とされる。

## 変更履歴

- 2027-01-01: 初回登録
