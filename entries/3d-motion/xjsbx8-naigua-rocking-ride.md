---
name: "奶蛙 · 秦宫摇摇车"
genre: "3d-motion"
url: "https://github.com/xjsbx8/naigua-rocking-ride"
repo: "xjsbx8/naigua-rocking-ride"
license: "unknown"
stars: 0
language: "HTML"
created: "2026-12-07"
updated: "2026-12-07"
forks: 0
open_issues: 0
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 2
size_kb: 708
archived: false
flags: ["unverified"]
risk_notes: "README称代码采用MIT许可，同时说明「奶蛙」及相关美术形象权利归原权利人，商用需先获授权；仓库API未识别到许可证文件，代码许可状态及素材权利边界需读者进一步核实。README中的功能与效果描述来自作者，未独立验证。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/dextune/status/2131222187210080278"]
fetched_at: "2026-12-27T21:21:05.429688+00:00"
---

# 奶蛙 · 秦宫摇摇车

## 出来ること

- 秦風の宮殿に奶蛙と摇摇车を配置したThree.jsのシーン。READMEによると、SDFとプログラム生成テクスチャでモデル・模様を生成し、摇摇车の揺れと奶蛙の慣性追従、拍に合わせた照明・音響を実装。Web Audioで五音音階の旋律と効果音を合成し、three-gpu-pathtracerによる累積型パストレーシング表示にも切り替えられる。

## 目的・背景

- 単一ファイルのウェブページで、外部画像・音声素材を読み込まずに3Dシーンと音を実行時生成する技術デモ。

## 依存関係

- README記載の技術スタックはthree.js、three-gpu-pathtracer、esbuild、Web Audio、Canvas 2D、Marching Cubes。ソース再ビルドにはnpm installが必要。依存パッケージのバージョンはREADMEに記載なし。

## 実行条件

- READMEではindex.htmlをChromeまたはEdgeで開く方法を案内し、双击で起動できるとしている。再ビルドはnpm install後にnode tools/build.mjs。スクリーンショット生成にはChromiumが必要。README記載の動作条件であり、独立確認はしていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順に従い、index.htmlをChromeまたはEdgeで開く。揺らす・投币する操作は摇摇车、投币ボタン、またはスペースキー。視点はドラッグとホイールで操作し、画面右上のボタンから音、巡游、投币、パストレーシング、全画面を切り替える。

## 変更履歴

- 2026-12-27: 初回登録
