---
name: "Kinetik"
genre: "other"
url: "https://github.com/varnholt/kinetik"
repo: "varnholt/kinetik"
license: "MIT"
stars: 2
language: "C++"
created: "2026-12-17"
updated: "2026-12-20"
forks: 0
open_issues: 0
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 24389
archived: false
flags: ["unverified"]
risk_notes: "README記載の機能と手順の実用性・再現性は独立確認していない。対応言語の明示的な記載は確認できず、日本語対応は不明。"
type: "repo"
added: "2026-12-21"
first_seen: "2026-12-21"
sources: ["https://x.com/dextune/status/2134589627428491287"]
fetched_at: "2026-12-21T03:09:44.610546+00:00"
---

# Kinetik

## 出来ること

- 2Dキャラクターの画像からボーンを使ったアニメーションを作成できる。手足をドラッグしてポーズを付け、動作中にドラッグした動きをキーとして記録する機能、パーツの変形、髪や布などのフォロースルー、スキン切り替えをREADMEが案内している。Spine JSONの読み込み・保存、スプライトシート、GIF、PNG連番、MP4/WebMなどの出力にも対応するとREADMEに記載。

## 目的・背景

- アーティスト向けの2Dキャラクター用ボーンアニメーションアプリ。絵からキャラクターを組み立て、ポーズとアニメーションを作り、ゲーム用データや動画などへ出力する用途としてREADMEで紹介されている。

## 依存関係

- ソースからビルドする場合、CMake 3.25以上とC++23コンパイラが必要。WindowsではVisual Studio 2022以降が必要とREADMEに記載。CMakeがその他の依存物をダウンロードすると説明されている。

## 実行条件

- 公式ReleasesからWindows、macOS、Linux向けzipを取得して展開し、`kinetik`を実行する手順がREADMEに記載されている。実機での起動は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. READMEのReleasesリンクから利用OS向けzipを取得して展開する。2. `kinetik`を起動する。3. 開始画面のサンプルを開くか、New character、Photoshop/Asepriteファイル、またはキャラクター画像から作成を始める。ソースビルドの場合は `cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release`、`cmake --build build` を実行する。

## 変更履歴

- 2026-12-21: 初回登録
