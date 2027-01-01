---
name: "Photofacette"
genre: "3d-motion"
url: "https://github.com/Facetguy/Photofacette"
repo: "Facetguy/Photofacette"
license: "GPL-3.0"
stars: 8
language: "Python"
created: "2026-12-27"
updated: "2026-12-29"
forks: 0
open_issues: 0
commits_30d: 20
commit_cadence: "daily"
commits_90d: 20
size_kb: 692
archived: false
flags: ["unverified"]
risk_notes: "READMEによると、動作確認環境はRTX 5070（12 GB VRAM）とRAM 32 GBのみ。記載された所要時間や出力品質は独立検証されていない。Photofacette本体はGPL v3だが、同梱・利用する各ツールとモデルには個別ライセンスがある。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/dextune/status/2139089278508716387"]
fetched_at: "2027-01-01T22:14:51.167014+00:00"
---

# Photofacette

## 出来ること

- 同じ物体の写真1〜10枚から、色付き3Dモデルを作成し、GLB・OBJ・STL・PLY形式で出力できる。完成モデルの平滑化と3Dプリント向け処理にも対応する。3Dファイルまたは自由利用ライセンスのSketchfabモデルから、写真を8枚または10枚自動生成する機能も記載されている。

## 目的・背景

- 写真からWindows PC上で3Dモデルを作成する独立プロジェクト。READMEでは、写真は外部へアップロードされないと説明している。

## 依存関係

- README記載の構成要素にはPixal3D、TRELLIS.2、MoGe-1、Direct3D-V3、DINOv3、ComfyUI、BiRefNet、U²-Net/rembg、Real-ESRGAN、RAFT、PyMeshLab、Gradio、trimeshが含まれる。各ツールおよび重みはPhotofacette本体に含まれず、それぞれのライセンスが適用される。

## 実行条件

- Windows 11、NVIDIA GPUとドライバー580以降、空き容量35〜40 GBが必要。作者が確認した環境はRTX 5070（VRAM 12 GB）とRAM 32 GB。Sketchfabリンク利用にはChromeまたはEdge、3Dファイルから写真を作る場合にはBlenderが必要。手動構築ではPython 3.12とGitを使用する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEの手順では、GitHubの最新リリースからPhotofacette-Setup.exeを取得し、起動して保存先とライセンスを確認してインストールする。セットアップはモデル等を約23 GB（より細かいレリーフを含める場合は約28 GB）ダウンロードする。手動構築のコマンド手順もREADMEに掲載されている。

## 変更履歴

- 2027-01-01: 初回登録
