---
name: "tvclaude"
genre: "coding-agent"
url: "https://github.com/runvnc/tvclaude"
repo: "runvnc/tvclaude"
license: "MIT"
stars: 13
language: "C++"
created: "2026-11-14"
updated: "2026-11-28"
forks: 1
open_issues: 1
commits_30d: 5
commit_cadence: "weekly"
commits_90d: 37
size_kb: 1323
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-16"
first_seen: "2026-12-16"
sources: ["https://x.com/RoundtableSpace/status/2121781479802036657"]
fetched_at: "2026-12-16T21:41:07.116300+00:00"
---

# tvclaude

## 出来ること

- Turbo Vision風のデスクトップ上でClaude CodeやAntigravity CLI（agy）のセッションを複数のウィンドウとして扱う。ウィンドウのタイル表示・カスケード表示、複数ワークスペース、セッション一覧や状態表示、テーマ変更、会話の再開に対応するとREADMEに記載されている。デスクトップの状態は保存され、次回起動時に復元される。

## 目的・背景

- Turbo PascalやTurbo C++を思わせる青いDOS風デスクトップで、Claude CodeとAntigravity CLIのセッションをウィンドウ管理するツール。READMEによると、tvtermをフォークし、現代版Turbo Visionを基盤としている。

## 依存関係

- README記載のビルド要件はCMake、C++14コンパイラ、libncursesw、同梱libvterm用のPerl。Linuxではlibgpmは任意。セッション利用にはClaude Codeおよび／またはAntigravity CLI（agy）がPATH上に必要。dtachはセッションを動かしたまま端末から切り離す場合に任意で利用する。

## 実行条件

- README記載の手順は、リポジトリを再帰クローンし、CMakeでReleaseビルドして実行する方法。例：`git clone --recursive https://github.com/runvnc/tvclaude.git`、`cd tvclaude`、`cmake . -B ./build -DCMAKE_BUILD_TYPE=Release`、`cmake --build ./build`。起動例は`./build/tvclaude`、フォルダーごとのClaudeセッションは`./build/tvclaude ~/a ~/b`、Antigravityセッションは`./build/tvclaude --agy ~/a ~/b`。READMEでは任意の端末で動作すると説明している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのBuildingに従って再帰クローン後にCMakeでビルドし、`./build/tvclaude`を実行する。フォルダーを指定すると、各フォルダーに対応するセッションを開ける。

## 変更履歴

- 2026-12-16: 初回登録
