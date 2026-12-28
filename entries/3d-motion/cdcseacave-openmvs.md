---
name: "openMVS"
genre: "3d-motion"
url: "https://github.com/cdcseacave/openMVS"
repo: "cdcseacave/openMVS"
license: "AGPL-3.0"
stars: 4376
language: "C++"
created: "2015-05-18"
updated: "2026-12-27"
forks: 1008
open_issues: 12
commits_30d: 4
commit_cadence: "weekly"
commits_90d: 11
size_kb: 8268
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係・実行条件。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/dextune/status/2125545041527533578"]
fetched_at: "2026-12-28T18:59:08.756436+00:00"
---

# openMVS

## 出来ること

- カメラ姿勢と疎な点群を含む入力から、シーンの高密度点群を再構成し、メッシュ面を推定・精細化してテクスチャ付きメッシュを出力する。READMEには、大きなシーンをメモリに収まる部分シーンへ分割し、順に再構成して統合するパイプラインも記載されている。

## 目的・背景

- Structure-from-Motionで得られるカメラ姿勢と疎な3D点群を受け取り、フォトグラメトリー工程の後半にあたる表面再構成を担う、コンピュータービジョン研究者向けのライブラリ。

## 依存関係

- READMEでは、再現可能なビルドにはCIワークフローで指定されたvcpkgコミットを使うよう案内している。具体的な依存パッケージ一覧は添付READMEに記載がない。

## 実行条件

- READMEはWindows、Ubuntu、macOS x64でのCIを示し、Windows x64の自動ビルド成果物にも言及している。大規模シーン向けには `scripts/python/MvsScalablePipeline.py scene.mvs` を実行する。詳細なビルド・使用手順はREADMEからリンクされたWikiを参照する案内がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の大規模シーン用コマンドは `scripts/python/MvsScalablePipeline.py scene.mvs`。通常の使用例とビルド手順はREADMEからリンクされたUsageおよびBuildingのWikiページを参照。

## 変更履歴

- 2026-12-28: 初回登録
