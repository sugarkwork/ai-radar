---
name: "opengametools"
genre: "other"
url: "https://github.com/jpaver/opengametools"
repo: "jpaver/opengametools"
license: "MIT"
language: "C++"
created: "2019-10-29"
updated: "2026-10-06"
forks: 43
open_issues: 20
commits_30d: 0
commit_cadence: "stale"
commits_90d: 1
size_kb: 312
archived: false
flags: ["unverified"]
risk_notes: "READMEの対応形式は主要なMagicaVoxelチャンクに限られ、rOBJは未対応。MATL/MATTはマージされず、古いMagicaVoxel版が書いたMATLの解析精度にも制限がある。"
stars: 430
type: "repo"
added: "2026-12-14"
first_seen: "2026-12-14"
sources: ["https://x.com/dextune/status/2121558772619575430"]
fetched_at: "2026-12-14T18:41:32.904065+00:00"
---

# opengametools

## 出来ること

- READMEによると、ogt_vox.hはMagicaVoxelの.voxシーンを読み込み、書き出し、マージするC++ライブラリ。モデル、配置、変換、パレット、マテリアル、レイヤー、グループ、表示状態、アニメーションのキーフレームなどを扱う。異なるパレットのマージでは最近傍色を使って元の色を保つよう試みる。また、ogt_voxel_meshify.hはボクセルグリッドをsimple、greedy、polygonの各方式で三角形メッシュに変換する。READMEでは、greedy方式はT字接合が生じることがあり、polygon方式も少数のケースで完全な水密性にならないとしている。

## 目的・背景

- 作者は、エンジンのインポーターで.vox内のモデルをメッシュ化したり、シーン情報を独自形式へ取り込む用途を説明し、アーティストがMagicaVoxelをレベルエディタや素材管理に使えると述べている。これはREADMEに記された作者の用途・説明であり、独立した性能評価ではない。

## 依存関係

- READMEの利用例はC/C++ソースにogt_vox.hを直接includeする構成。別途、独自のファイル処理で.voxファイルをメモリバッファへ読み込む。外部ライブラリ依存はREADMEの提示範囲では確認できない。

## 実行条件

- CまたはC++プロジェクトで利用する。READMEに記載された読み込み手順は、OGT_VOX_IMPLEMENTATIONを定義してogt_vox.hをincludeし、.voxファイルをバッファへ読み込んでogt_vox_read_sceneへ渡すもの。MagicaVoxelでの書き出しファイルの読み込みについて、作者はバージョン0.99.3-alphaで自身のファイル群を確認したと記載している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例に沿って、(1) C/C++ソースで`#define OGT_VOX_IMPLEMENTATION`の後に`#include "ogt_vox.h"`、(2) 独自のファイル処理で.voxをメモリバッファへ読み込み、(3) `ogt_vox_read_scene(buffer, buffer_size)`へ渡してシーンを得る、(4) シーン情報を利用し、(5) `ogt_vox_destroy_scene(scene)`で確保メモリを解放する。

## 変更履歴

- 2026-12-14: 初回登録
