---
name: "COLMAP"
genre: "3d-motion"
url: "https://github.com/colmap/colmap"
repo: "colmap/colmap"
license: "unknown"
stars: 13469
language: "C++"
created: "2014-08-16"
updated: "2026-12-16"
forks: 2268
open_issues: 815
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 87488
archived: false
flags: ["unverified"]
risk_notes: "投稿文は「Brush」をRust製3D Gaussian Splattingエンジンとして紹介していますが、確認済みの対象はCOLMAPです。COLMAPのREADMEが説明するのはSfM/MVSであり、投稿文のBrushやRust/WebGPUの主張との関係は確認できていません。README記載の手順・機能も実用性や再現性は未確認です。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-17"
first_seen: "2026-12-17"
sources: ["https://x.com/kenonews/status/2132991921714823341"]
fetched_at: "2026-12-17T02:39:13.436629+00:00"
---

# COLMAP

## 出来ること

- 公式READMEによると、COLMAPはSfM（Structure-from-Motion）とMVS（Multi-View Stereo）の汎用パイプラインで、GUIとコマンドラインを備え、順序付き・順序なしの画像コレクションを再構成できます。

## 目的・背景

- 画像コレクションから3D再構成モデルを作るためのソフトウェアです。READMEは研究利用時の関連論文の引用も案内しています。

## 依存関係

- READMEは既存研究やサードパーティ依存（特にceres-solver、poselib、sift-gpu、vlfeat）に言及しています。個別の依存関係や構成条件はインストール文書を参照してください。

## 実行条件

- READMEはWindows向けバイナリ、Linux/Unix/BSD向けバイナリの案内、Dockerイメージ、Condaパッケージ、Pythonバインディングを掲載しています。ソースからビルドする場合は公式インストール文書を参照してください。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEのGetting Startedは、(1) バイナリをダウンロードするかソースからビルド、(2) サンプルデータセットまたは手持ちの画像を用意、(3) 自動再構成を使い、クリック1回またはコマンド1つでモデルを作成、という手順を示しています。

## 変更履歴

- 2026-12-17: 初回登録
