---
name: "Goxel"
genre: "other"
url: "https://github.com/guillaumechereau/goxel"
repo: "guillaumechereau/goxel"
license: "GPL-3.0"
stars: 3296
language: "C++"
created: "2015-10-05"
updated: "2026-07-26"
forks: 291
open_issues: 133
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 54204
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係・実行条件。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/awe0_io/status/2137028971581804583"]
fetched_at: "2026-12-28T16:33:17.487653+00:00"
---

# Goxel

## 出来ること

- キューブで構成される3D画像を作成できます。READMEにはレイヤー、Marching Cubeレンダリング、プロシージャルレンダリング、レイトレーシング、OBJ・PYL・PNG・MagicaVoxel・Qubicle形式へのエクスポートが挙げられています。

## 目的・背景

- ボクセルグラフィックスを作成するためのエディターです。

## 依存関係

- ソースからビルドする場合、README記載のLinux/BSD向け依存パッケージはscons、pkg-config、libglfw3-dev、libgtk-3-devです。WindowsではMSYS2 MinGW環境と、README記載のGCC・GLFW・libtre・scons・makeが必要です。

## 実行条件

- READMEではLinux、BSD、Windows、macOSで動作すると説明されています。WindowsのビルドにはMSYS2 MinGWを使い、MSVCではコンパイルできないと記載されています。リリース版のダウンロード先とiOS・Android版の案内もあります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Linux/BSDでは依存パッケージを導入後、`make release`を実行します。WindowsではREADME記載のMSYS2パッケージを導入後、`make release`を実行します。

## 変更履歴

- 2026-12-28: 初回登録
