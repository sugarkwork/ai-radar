---
name: "fake-bpy-module"
genre: "3d-motion"
url: "https://github.com/nutti/fake-bpy-module"
flags: ["unverified"]
risk_notes: "投稿が述べるエージェント生成スクリプトの破損低減効果はREADMEでは確認できない。"
repo: "nutti/fake-bpy-module"
stars: 1840
forks: 128
open_issues: 4
size_kb: 1881
language: "Python"
created: "2017-10-01"
updated: "2026-12-19"
archived: false
license: "MIT"
commits_30d: 7
commits_90d: 7
commit_cadence: "weekly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/kenonews/status/2121382266915955143"]
fetched_at: "2026-12-21T06:54:45.240469+00:00"
---

# fake-bpy-module

## 出来ること

- Blender Python APIの補完用モジュールをIDEで利用できる。READMEではPyPIパッケージと事前生成モジュールの提供を説明している。

## 目的・背景

- Blender向けPythonコードの編集時に、一般的なIDEでコード補完を利用するためのプロジェクト。

## 依存関係

- Pythonのtypingモジュールと型ヒントを使用する。

## 実行条件

- Python 3.8以上。Blenderの対象版に対応するパッケージを選択する。PyCharmでは大きなモジュールの補完用にidea.max.intellisense.filesizeを2600より大きく設定するようREADMEに記載がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 対象Blender版に合わせてpipでインストールする。最新版向けは `pip install fake-bpy-module`、Blender 2.93向けは `pip install fake-bpy-module-2.93`。事前生成版を使う場合はReleasesから取得し、IDE別の設定文書に従う。

## 変更履歴

- 2026-12-22: 初回登録
