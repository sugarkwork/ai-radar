---
name: "Box2D"
genre: "other"
url: "https://github.com/erincatto/box2d"
repo: "erincatto/box2d"
license: "MIT"
stars: 10615
language: "C"
created: "2015-03-14"
updated: "2026-12-29"
forks: 1843
open_issues: 12
commits_30d: 5
commit_cadence: "weekly"
commits_90d: 14
size_kb: 19183
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係・実行条件。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/AKhomssi/status/2138503918607093899"]
fetched_at: "2027-01-01T21:34:35.509809+00:00"
---

# Box2D

## 出来ること

- 2Dゲーム向けの物理エンジンです。READMEには連続衝突検出、複数形状、レイキャストや重なり判定、センサー、剛体ソルバー、各種ジョイント、キャラクター移動機能が記載されています。サンプルには機能や性能を示すものが含まれます。

## 目的・背景

- ゲーム向けの2D物理を提供します。作者はLLMをユニットテスト、サンプルアプリ、Box2DとBox3D間のコード移行、ビルド設定、コードレビュー、ベンチマークに使用しているとREADMEに記載しています。

## 依存関係

- READMEのビルド手順ではCMakeとGitを使用します。ライブラリのビルドにはC17対応コンパイラが必要で、サンプルのビルドにはC++20対応コンパイラが必要です。

## 実行条件

- READMEではWindows、Linux、macOSでのビルドと実行に対応するとされています。Visual Studioを使う場合は2022以降が必要です。SIMDにはSSE2、AVX2、Neon（AArch64）を使用し、`BOX2D_DISABLE_SIMD`で無効化できます。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- CMakeとGitをインストールし、Windowsでは`cmake --preset windows`の後に`cmake --build --preset windows-release`、Linuxでは`cmake --preset linux-release`の後に`cmake --build --preset linux-release`、macOSでは`cmake --preset macos`の後に`cmake --build --preset macos-release`を実行します。

## 変更履歴

- 2027-01-01: 初回登録
