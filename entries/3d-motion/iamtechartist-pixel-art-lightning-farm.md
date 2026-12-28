---
name: "Pixel Art Lightning Farm"
genre: "3d-motion"
url: "https://github.com/iamtechartist/pixel-art-lightning-farm"
repo: "iamtechartist/pixel-art-lightning-farm"
stars: 18
forks: 5
open_issues: 0
size_kb: 6051
language: "JavaScript"
created: "2026-12-08"
updated: "2026-12-08"
archived: false
license: "MIT"
commits_30d: 1
commits_90d: 1
commit_cadence: "monthly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 実行条件。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/dextune/status/2130912901883941269"]
fetched_at: "2026-12-28T04:00:12.827137+00:00"
---

# Pixel Art Lightning Farm

## 出来ること

- ブラウザー上でthree.jsの3Dシーンを低解像度で描画し、深度差と法線の変化から輪郭線を加え、48色パレットへの最近傍色選択と4×4の順序ディザリングを行う。READMEでは、稲妻、雨、火花、煙、音声合成などを含むデモも説明している。

## 目的・背景

- 3Dシーンをピクセルアート風に表示するデモと、その描画処理およびBlenderでシーンを組み立てるスクリプトを公開している。

## 依存関係

- READMEによると、three.js 0.187とViteを使用し、それ以外の依存はない。

## 実行条件

- Node.js 20.19以上、WebGL 2対応の現行ブラウザーが必要。デモはブラウザーで開いてEnterを押し、ロッドをクリックして操作する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。
素材ライセンス: MIT。READMEはコード、3Dモデル、音声を対象とし、個人・商用制作での使用、改変、配布を認めると記載。再配布するコピーにはライセンスファイルを同梱する必要がある。（出典: https://github.com/iamtechartist/pixel-art-lightning-farm）
商用利用: README上は、コード・3Dモデル・音声を個人または商用作品に使用可能。再配布時はライセンスファイルを同梱する条件。Techartistの名前とロゴはライセンス対象外。（出典: https://github.com/iamtechartist/pixel-art-lightning-farm）
クレジット表記: 対象: リポジトリのMITライセンス対象であるソフトウェア・モデル等。コピーまたは実質的な部分を配布する場合、著作権表示と許諾表示をそのコピーに含める必要があります。クレジット掲載を別途求める記載は確認できません。指定表示: “Copyright (c) 2026 Techartist” とMIT許諾文。（出典: https://github.com/iamtechartist/pixel-art-lightning-farm/blob/main/LICENSE）
対応ファイル形式: 対象: 公開リポジトリのコードと同梱・生成物。READMEに明記された形式は `.js`（例: `src/pixel.js`）、`.json`（例: `src/palette.json`、`src/layout.json`）、`.glb`（`public/farm.glb`）、`.py`（`art_src/build_farm.py`、`art_src/reexport.py`）、`.blend`（`art_src/farm.blend`）です。BlenderスクリプトはBlender 5.3で構築すると記載されていますが、`.blend`ファイル自体の対応版は明記されていません。（出典: https://github.com/iamtechartist/pixel-art-lightning-farm）

## 最短手順

- リポジトリを取得して `npm install`、`npm run dev` を実行する。Blenderモデルを再生成する場合は `blender -b --python art_src/build_farm.py -- --bake --export` を実行する。

## 変更履歴

- 2026-12-28: 初回登録
