---
name: "libtcod"
genre: "other"
url: "https://github.com/libtcod/libtcod"
repo: "libtcod/libtcod"
license: "BSD-3-Clause"
stars: 1253
language: "C"
created: "2016-10-05"
updated: "2026-12-18"
forks: 88
open_issues: 24
commits_30d: 22
commit_cadence: "daily"
commits_90d: 95
size_kb: 41644
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係・実行条件。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/dextune/status/2125423981335556301"]
fetched_at: "2026-12-28T10:46:51.166430+00:00"
---

# libtcod

## 出来ること

- ローグライク開発向けのAPIを提供する。READMEにはtrue colorコンソール、経路探索、視界判定、タイルベースの端末エミュレーター、ノイズ生成が挙げられている。サンプルアプリケーションはC、C++、Pythonで提供される。

## 目的・背景

- ローグライクでよく使われる機能をまとめた、portableなライブラリとして説明されている。

## 依存関係

- Vcpkg経由で導入する方法、Git submoduleとして追加してCMakeのadd_subdirectoryを使う方法、FetchContentを使う方法がREADMEに記載されている。必要な依存関係の詳細はCONTRIBUTING.md参照とされており、ここでは確認できない。

## 実行条件

- C/C++向けのWindowsおよびmacOSバイナリがGitHub Releasesにある。C++ライブラリのため、利用側アプリで適切なランタイム配布が必要になる場合がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- CMakeLists.txtでFetchContentを利用する場合、FetchContent_DeclareでlibtcodのGitリポジトリを指定し、FetchContent_MakeAvailable(libtcod)の後にtarget_link_libraries(${PROJECT_NAME} PRIVATE libtcod::libtcod)でリンクする。

## 変更履歴

- 2026-12-28: 初回登録
