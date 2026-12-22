---
name: "Coldtype"
genre: "3d-motion"
url: "https://github.com/coldtype/coldtype"
repo: "coldtype/coldtype"
license: "Apache-2.0"
stars: 346
language: "Python"
created: "2019-06-05"
updated: "2026-08-10"
forks: 25
open_issues: 23
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 31379
archived: false
flags: ["unverified"]
risk_notes: "READMEではalpha品質でAPIが変更される可能性を明記。Blender連携にはPythonバージョンの一致が必要。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/e1genqq/status/2122081757101223992"]
fetched_at: "2026-12-21T13:44:51.666787+00:00"
---

# Coldtype

## 出来ること

- 文字のサイズ、字間、回転、配置、輪郭などをコードで指定して描画できる。READMEは文字アニメーションの作例とBlender連携例を案内している。

## 目的・背景

- Goodhertzのプロジェクトや文字アニメーション向けに書かれた、プログラムによるタイポグラフィの制作ライブラリ。

## 依存関係

- READMEの起動例ではuvを使用する。Blender連携ではb3denvを使ってBlender内のPythonバージョンを調べる。依存パッケージの完全な一覧は添付READMEに記載されていない。

## 実行条件

- 起動例はuvを前提とする。Blender連携では仮想環境のPythonをBlender内蔵のPythonと同じバージョンに合わせる。OS別の対応条件は添付READMEでは不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのサンプルをtest.pyとして保存し、uvx coldtype test.pyを実行する。READMEによれば専用ウィンドウに描画が表示される。Blender連携では uvx b3denv python --version でバージョンを確認し、対応する3.XXを指定して uv init --python 3.XX、uv add coldtype、uv run coldtype demoblender の順に実行する。連携ファイルの例は uv run coldtype demoblender -p b3dlo。

## 変更履歴

- 2026-12-22: 初回登録
