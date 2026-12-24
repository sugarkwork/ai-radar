---
name: "江南老家：Blender一镜到底场景与渲染工程"
genre: "3d-motion"
url: "https://github.com/garycaogan/gary-hometown-3d"
flags: ["unverified"]
risk_notes: "READMEではWindowsは未テストでWSLを推奨。コードはMIT、シーンファイル・テクスチャ・文書はCC BY 4.0と記載されており、リポジトリ全体をMITライセンスと扱わないこと。"
repo: "garycaogan/gary-hometown-3d"
stars: 163
forks: 22
open_issues: 0
size_kb: 9107
language: "Python"
created: "2026-12-24"
updated: "2026-12-24"
archived: false
license: "MIT"
commits_30d: 2
commits_90d: 2
commit_cadence: "monthly"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/KOF97AI/status/2136048274675294313"]
fetched_at: "2026-12-24T19:23:31.646978+00:00"
---

# 江南老家：Blender一镜到底场景与渲染工程

## 出来ること

- Blenderで浙江省の農村の家屋、台所、庭、柿の木などを含むシーンを組み立て、カメラ経路に沿った映像をレンダーできる。READMEには、任意のカメラ位置から見られるシーン、後処理、音声処理、複数のクラウドGPUにフレームを分けるスクリプトと運用手順があると記載。

## 目的・背景

- 作者は、46秒のワンカット映像をBlenderの3Dシーンから制作した工程を公開。READMEによると、シーンやカメラ等をコードで作成し、写真を参照した測光調整や、スマートフォン風の後処理を行った。AI判定の盲検では混ぜた12枚すべてに破綻を指摘されたとも報告している。これらの制作結果・評価はREADME記載の作者報告で、独立検証ではない。

## 依存関係

- README記載の実行環境はBlender 5.2 LTS、Python 3.10以上、約3 GBのディスク容量。Python依存パッケージはリポジトリのrequirements.txtからインストールする手順。外部素材の取得にはPoly Haven素材用のスクリプトを使い、作者作成のテクスチャ等はReleaseのscene-tex.zipから配置する。

## 実行条件

- READMEではmacOSとLinuxで実行したとし、Windowsは未テストのためWSLを推奨。laojia.blendを開いて確認する場合はメモリ4 GB以上、16 GBのマシンで開けるとの作者記載。全シーン構築には16 GBで余裕が少なく32 GBを推奨し、1080pフレームのレンダーには約10 GBのVRAMが必要と説明。これらの数値は作者の記載で独立測定ではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順では、リポジトリをcloneし、Python仮想環境を作成してrequirements.txtをインストールする。`tools/ph.py need`でPoly Haven素材を取得し、Releaseのscene-tex.zipをリポジトリ直下に展開した後、`./bl preview --mods house_in,hall --cam 0,4.52,1.22 --look -0.03,3.65,0.98 --res 480x270 --spp 16 --out out/table.jpg`で小さなプレビューを作成する。既成シーンの確認だけならReleaseの`laojia.blend`をダウンロードしてBlenderで開く手順も記載されている。

## 変更履歴

- 2026-12-24: 初回登録
