---
name: "Printrun"
genre: "other"
url: "https://github.com/kliment/Printrun"
repo: "kliment/Printrun"
license: "GPL-3.0"
stars: 2655
language: "G-code"
created: "2011-05-10"
updated: "2026-11-05"
forks: 1021
open_issues: 219
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 111943
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・依存関係。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/hsianghui/status/2133841064637456543"]
fetched_at: "2026-12-24T06:00:02.058837+00:00"
---

# Printrun

## 出来ること

- 3DプリンターやCNC機器向けのホストソフトウェア群。printcore.pyはRepRapホストを作るためのライブラリ、pronsole.pyはタブ補完付きの対話式コマンドラインホスト、pronterface.pyはpronsoleと同じ機能を持つGUIホスト。便利なスクリプトも含む。

## 目的・背景

- READMEでは、3Dプリンターやその他のCNC機器を操作するホストソフトウェア群として紹介されている。

## 依存関係

- ソースからの導入手順ではPythonとpipを使用し、仮想環境の利用を推奨。LinuxではwxPython 4のwheelを別途用意する場合があると記載。

## 実行条件

- READMEのWindows向けソースビルド手順はPython 3.8〜3.13を対象とし、free-threaded版のPython 3.12および3.13を除外。Git for WindowsとCコンパイラ環境も必要と記載されている。Linux/macOS向け手順ではPython環境を用意する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- PyPIから導入する場合は、Linux/macOSで `python -m pip install Printrun`、Windowsで `py -m pip install Printrun`。READMEは仮想環境を推奨している。

## 変更履歴

- 2026-12-24: 初回登録
