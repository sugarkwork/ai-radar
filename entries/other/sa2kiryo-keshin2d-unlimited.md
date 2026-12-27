---
name: "Keshin2D Unlimited"
genre: "other"
url: "https://github.com/sa2kiryo/Keshin2D-Unlimited"
repo: "sa2kiryo/Keshin2D-Unlimited"
stars: 213
forks: 25
open_issues: 1
size_kb: 152335
language: "Python"
created: "2026-11-30"
updated: "2026-12-27"
archived: false
license: "MIT"
commits_30d: 52
commits_90d: 82
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/dextune/status/2131448939551629442"]
fetched_at: "2026-12-27T15:36:59.129463+00:00"
---

# Keshin2D Unlimited

## 出来ること

- 公式READMEによると、パーツに分けた絵をWebGL2でメッシュ変形し、顔の向き・視線・まばたき・表情・口・髪や飾りの揺れを描画する2Dブラウザアバターです。マウス、Webカメラ、おまかせの3種類で動かせ、マイク音声の母音に合わせた口パクにも対応すると説明されています。カメラ映像とマイク音声はブラウザ内で処理するとREADMEに記載されています。

## 目的・背景

- 公式READMEでは、専用のモデリングソフトを使わず、キャラクターの絵1枚から自分のモデルを作れることを紹介しています。同梱の「うさぎ」「うさぎv2」「あくま」「くろ」「しろ」は、作者の絵をもとにこのリポジトリの道具と手順で作ったモデルと説明されています。

## 依存関係

- 同梱モデルを動かす場合、README記載の要件はPython 3.8以上とWebGL2対応ブラウザです。標準ライブラリだけで動き、追加インストールは不要とされています。自分のキャラクターを作る場合は別途、Python 3.10以上、numpy・opencv-python・pillow、Node.js 22以上、画像生成環境、AIコーディングエージェント、Real-ESRGANとVulkan対応GPUが必要と記載されています。

## 実行条件

- READMEではWindows上で作成・動作確認し、ChromeとEdgeで確認したとしています。FirefoxとSafariは未確認です。macOSとLinuxはGitHub Actionsの画面なしChrome・GPUなし環境で起動と表示・操作検査を通した範囲の確認で、実機画面での確認は未実施と説明されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリをZIPで取得して展開するかgit cloneし、Windowsではstart.bat、macOS・Linuxでは./start.sh（必要ならsh start.sh）、またはpython tools/serve.pyを実行します。ブラウザで開いた後、パネル上部から同梱モデルを選択できます。index.htmlを直接開く方法は動作しないとREADMEに記載されています。

## 変更履歴

- 2026-12-27: 初回登録
