---
name: "spx"
genre: "coding-agent"
url: "https://github.com/goplus/spx"
repo: "goplus/spx"
license: "Apache-2.0"
stars: 127
language: "Go"
created: "2021-07-26"
updated: "2026-12-24"
forks: 36
open_issues: 15
commits_30d: 78
commit_cadence: "daily"
commits_90d: 100
size_kb: 49345
archived: false
flags: ["unverified"]
risk_notes: "README記載の機能・手順を根拠に登録。動作の独立検証は未実施。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/dextune/status/2125039196746535099"]
fetched_at: "2026-12-27T19:37:31.860081+00:00"
---

# spx

## 出来ること

- Scratch互換の2Dゲームエンジン。READMEでは、Go/XGoでのゲーム作成、起動・メッセージイベント、スプライトのクローンと破棄、スプライトごとの変数と全スプライト共有変数、デスクトップおよびWebでの実行例を説明している。

## 目的・背景

- READMEは、Scratchスタイルのゲームを作成するエンジンとして紹介し、イベントやクローン、ステージ上の変数表示を学べるチュートリアルを掲載している。

## 依存関係

- README記載のビルド準備にはGit、Make、Go、XGo CLIが必要。xgoをPATHに設定する。WindowsではGit Bashとmingw-w64が必要。WebプレビューにはPython 3が必要。固定バージョンはinternal/release/runtime.lock.jsonに記載されている。

## 実行条件

- READMEの例では、リポジトリをcloneしてmake installを実行し、make list-demosやmake run DEMO_INDEX=2でデモを起動する。Webプレビューはmake runweb DEMO_INDEX=2。Webコンポーネントは初回プレビュー時に準備される場合がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順: `git clone https://github.com/goplus/spx.git`、`cd spx`、`make install`、`make list-demos`、`make run DEMO_INDEX=2`。Webプレビューは`make runweb DEMO_INDEX=2`。

## 変更履歴

- 2026-12-27: 初回登録
