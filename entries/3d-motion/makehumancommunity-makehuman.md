---
name: "MakeHuman"
genre: "3d-motion"
url: "https://github.com/makehumancommunity/makehuman"
repo: "makehumancommunity/makehuman"
license: "unknown"
stars: 1710
language: "Python"
created: "2017-04-05"
updated: "2024-08-19"
forks: 355
open_issues: 75
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 72687
archived: false
flags: ["unverified"]
risk_notes: "READMEと提供されたリポジトリ情報ではライセンスを確認できない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-20"
first_seen: "2026-12-20"
sources: ["https://x.com/0xKense1/status/2134300535754805653"]
fetched_at: "2026-12-20T07:26:45.116875+00:00"
---

# MakeHuman

## 出来ること

- MakeHumanアプリケーションのソースコードを提供するリポジトリ。READMEは、ソースから依存パッケージとアセットを用意してアプリを起動する手順を案内している。

## 目的・背景

- ソースからMakeHumanを実行するための公式README記載の手順をまとめた。機能や品質の独立評価は行っていない。

## 依存関係

- README記載のPythonパッケージはnumpy、PyQt5、PyOpenGL。アセット取得用にGitとGit LFSが必要。コミュニティプラグイン用の追加パッケージとしてjupyterlab、qtconsoleも挙げられている。

## 実行条件

- Python 3.6.x以降。Windowsでは64-bit Pythonが必須とREADMEに記載。LinuxではOSのパッケージ管理経由の依存関係導入が推奨され、Windowsではpipによる導入手順が示されている。MacはWindowsと同じ手順で動くはずだが十分にテストされていないとREADMEに記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Python 3.6.x以降、Git（Git LFS対応）を用意し、gitコマンドをPATHから使えるようにする。
2. `https://github.com/makehumancommunity/makehuman.git`をcloneするか、ソースZIPを取得する。
3. READMEの手順でPython依存関係をインストールする。Windowsでは`pip install -r requirements.txt`、Linuxではディストリビューション別のパッケージ導入または同コマンドが案内されている。
4. ソース内の`makehuman`サブディレクトリで`download_assets_git.py`を実行する。
5. `makehuman.py`を実行する。Windowsは`python makehuman.py`、Debian/Ubuntu/Mint等は`python3 makehuman.py`。READMEに記載された手順であり、独立した実行確認はしていない。

## 変更履歴

- 2026-12-20: 初回登録
