---
name: "Image2Live for Live2D"
genre: "3d-motion"
url: "https://github.com/KUMAVINI/Image2Live-for-live2d"
repo: "KUMAVINI/Image2Live-for-live2d"
license: "GPL-3.0"
stars: 8
language: "Python"
created: "2026-12-19"
updated: "2026-12-24"
forks: 0
open_issues: 0
commits_30d: 20
commit_cadence: "daily"
commits_90d: 20
size_kb: 70589
archived: false
flags: ["unverified"]
risk_notes: "READMEのKuma例では自動リギング時に口形状とテクスチャ配置について10件の警告が出ており、Live2D Cubismで使う前に口形状とパーツ順を確認するよう記載されている。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/dextune/status/2136114424402309452"]
fetched_at: "2026-12-24T21:49:38.449817+00:00"
---

# Image2Live for Live2D

## 出来ること

- 単一イラストのパーツをSee-throughで分離し、PSD2Liveで自動リギングとモーション生成を行うWindows用エディター。パーツの表示切り替えや編集、GIF・PSDなどへの出力、SAMを使った選択範囲の再編集手順がREADMEに記載されている。Kuma例では13パーツに分離し、NodモーションをGIF出力している。

## 目的・背景

- READMEは、1枚のイラストから動くキャラクターを作ることを目的として説明している。作者は使いやすさと自動リギング品質を今後も改善すると述べている。

## 依存関係

- READMEの導入手順では、初回インストールにインターネット接続、PowerShell、curl.exeが必要。互換性のあるPython 3.14がない場合はuvがユーザー領域に専用Pythonを取得する。AIエンジン、モデル、PSD2Live、FFmpeg、SAM、Big-LaMaは選択したインストール先に保存される。

## 実行条件

- README記載の対象環境はWindows 10/11 x64。source ZIPを展開してstart.cmdを実行する。インストール先のパスにはASCII文字のみ使用できると記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEの導入手順：Windows 10/11 x64でsource ZIPをダウンロードして書き込み可能な場所に展開し、start.cmdを実行する。AI Setupでモデル規約を確認して「Install AI + Basic Tools」を選ぶ。画像を開き、必要に応じてBackground / Hat設定を調整して分離を開始する。分離結果を確認後「Create Model」でリギングし、Save GIFまたはExportから出力する。READMEのKuma例では自動リギングに警告が出ており、Live2D Cubismで使う前に口形状とパーツ順を確認するよう案内されている。

## 変更履歴

- 2026-12-24: 初回登録
