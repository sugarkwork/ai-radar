---
name: "London Fox"
genre: "3d-motion"
url: "https://github.com/petergpt/london-fox"
flags: ["unverified"]
risk_notes: "README記載のビルド確認を独立に再現したものではない。形状の遠側・下面・細かな模様・実寸は推定とREADMEに記載されている。"
repo: "petergpt/london-fox"
stars: 30
forks: 2
open_issues: 0
size_kb: 96603
language: "C++"
created: "2026-12-30"
updated: "2026-12-30"
archived: false
license: "MIT"
commits_30d: 1
commits_90d: 1
commit_cadence: "monthly"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/tokufxug/status/2138457074497700275"]
fetched_at: "2026-12-31T09:09:27.312309+00:00"
---

# London Fox

## 出来ること

- C++ソフトウェアレンダラーでPNGを生成し、ローカルHTMLのWebGPUビューアーで生成した形状の動作を再生できる。リポジトリには39版のC++コード、調整済み入力、動作トラック、ビューアー、モデルガイドが含まれる。

## 目的・背景

- 49.6秒の映像をもとにロンドンのアカギツネをC++で再構成したプロジェクト。READMEでは最終モデル「Hawthorn」を253関節、曲線状の毛1,274,242本として説明している。元映像はリポジトリ外にある。

## 依存関係

- README記載のビルド要件はPython 3.9以降、Clang、C++17、pkg-config、libpngの開発用ファイル。インタラクティブビューアーにはNumPyが必要。

## 実行条件

- リポジトリのルートで `python3 fox.py render 39` を実行すると4枚のPNGを生成する。ビューアーは `python3 fox.py view 39` でHTMLを作成し、ハードウェアアクセラレーションを有効にしたWebGPU対応ブラウザーで開く。ビューアーはオフライン動作とREADMEに記載。版番号は1〜39に置き換えられる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Python 3.9以降、Clang/C++17、pkg-config、libpng開発用ファイルを用意する。2. リポジトリルートで `python3 fox.py render 39` を実行し、`build/39/work/stand-turn.png` を開く。3. ビューアーを使う場合は仮想環境を作成してNumPyをインストールし、`python3 fox.py view 39` を実行して `build/39/index.html` をWebGPU対応ブラウザーで開く。

## 変更履歴

- 2026-12-31: 初回登録
