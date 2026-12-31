---
name: "GLGMesh"
genre: "3d-motion"
url: "https://github.com/Edgechasers/GLGMesh"
repo: "Edgechasers/GLGMesh"
license: "unknown"
flags: ["unverified"]
risk_notes: "READMEによると、GLGMeshのコードは独自のソース公開ライセンスで、商用ソフトウェアへの統合等には別途書面ライセンスが必要です。生成アセットの利用には「powered by GLGMesh」のクレジットが必要で、同梱コード・モデル・依存物には個別のライセンスやアクセス条件が適用されます。README記載の性能や出力品質は独立実測ではありません。 GitHub APIでライセンスを確認できていません。"
stars: 5
forks: 0
open_issues: 0
size_kb: 11195
language: "Python"
created: "2026-11-07"
updated: "2026-11-07"
archived: false
commits_30d: 0
commits_90d: 2
commit_cadence: "stale"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/cutetoxicguy/status/2138509146475372772"]
fetched_at: "2026-12-31T19:32:43.585562+00:00"
---

# GLGMesh

## 出来ること

- 参照画像から、三角形数の上限を指定したテクスチャ付きGLBを生成できます。Prototype、Medium quality、High quality、Production V1、Production V2の5パイプラインがあり、ブラウザ作業画面で回転・角度変更・テクスチャ切替を行い、GLBを書き出せます。Productionの結果は保存された高密度形状から別の三角形数へ再サンプリングできます。

## 目的・背景

- 参照画像からゲームエンジンや3Dエディターで利用する出発点となる3Dアセットを作るツールです。READMEは完成済みゲームアートではないと説明し、シルエット、薄い部位、UV継ぎ目、テクスチャ、リギングや変形用トポロジーなどの確認・後処理が別途必要としています。

## 依存関係

- READMEのQuick startではPython 3.12、Blender 5.2以降、Git、Xcode Command Line Toolsを事前に用意するとしています。セットアップは依存物、ソースリポジトリ、モデル重みをruntime/へダウンロードします。モデルによってはHugging Faceアカウントとアクセス承認が必要です。

## 実行条件

- Apple Silicon Macとユニファイドメモリ16 GB以上を想定し、MLX、PyTorch MPS、Metalを利用します。README記載のリリースはWindows、Linux、Intel Mac、CUDA実行に対応していません。初回セットアップにはネットワークが必要で、推論はセットアップ後にローカル実行します。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリ内で `./glgmesh.sh doctor`、`./glgmesh.sh setup fast`、`./glgmesh.sh ui` を実行し、画面で画像、パイプライン、Output trianglesを指定して生成します。CLIでは `./glgmesh.sh run concept.png --mode fast --triangles 5000` のように実行できます。

## 変更履歴

- 2026-12-31: 初回登録
