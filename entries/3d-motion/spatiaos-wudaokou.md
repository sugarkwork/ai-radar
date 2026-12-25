---
name: "Wudaokou · 五道口"
genre: "3d-motion"
url: "https://github.com/SpatiaOS/Wudaokou"
repo: "SpatiaOS/Wudaokou"
stars: 59
forks: 12
open_issues: 0
size_kb: 86546
language: "Python"
created: "2026-12-15"
updated: "2026-12-15"
archived: false
license: "GPL-3.0"
commits_30d: 5
commits_90d: 5
commit_cadence: "weekly"
flags: []
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
risk_notes: ""
sources: ["https://x.com/dextune/status/2133532683812696064"]
fetched_at: "2026-12-25T04:59:09.495657+00:00"
---

# Wudaokou · 五道口

## 出来ること

- 北京・五道口の約2.38 km²を再構成したBlenderシーンを開き、65台のカメラを使って撮影や再レンダリングができる。12ショットの映画と約976 mの連続カメラ飛行の制作コードを収録。完成シーン、再構築用SourceKit、4K映像がリリースで配布されている。

## 目的・背景

- 映画制作向けの芸術的な都市再構成。作者はCodexを使い、中国語のプロンプトから制作し、街路レベルの確認と修正を重ねたと説明している。店舗外観は複数年の資料を混合し、内部・背面・遠景は簡略化されている。測量やナビゲーション用途の精度は保証されていない。

## 依存関係

- 完成シーンはBlender 4.5.17 LTS向け。READMEによればアドオンやスクリプト自動実行は不要。ソースからのオフライン再構築にはリリースのSourceKit.zipに含まれる地図・標高データ、テクスチャ、車両メッシュなどを使用する。GitHubの自動生成ソースアーカイブにはこれらのバイナリ素材が含まれない。

## 実行条件

- 完成シーンはWudaokou.blend。コードはPythonで、rebuild.pyがシーン組み立てを統括する。CLIレンダリングと独自カメラ姿勢の設定はexamples/README.md、再構築はREPRODUCE.mdを参照。原作コードはGPL-3.0-or-later、原作アートと映画はCC BY 4.0、地図データはODbL 1.0。その他の素材はLICENSES.mdを参照。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- v1.0.0リリースからWudaokou.blendを取得し、Blender 4.5.17 LTSで開く。Solid表示で構図を確認してからCyclesプレビューに切り替える。生成処理を読む場合はrebuild.pyとsrc/assemble.pyを起点にし、再構築にはSourceKit.zipとREPRODUCE.mdを使用する。

## 変更履歴

- 2026-12-25: 初回登録
