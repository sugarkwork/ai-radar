---
name: "Macad|3D"
genre: "3d-motion"
url: "https://github.com/Macad3D/Macad3D"
repo: "Macad3D/Macad3D"
stars: 620
forks: 153
open_issues: 8
size_kb: 53655
language: "C#"
created: "2020-11-29"
updated: "2026-12-22"
archived: false
license: "MIT"
commits_30d: 22
commits_90d: 35
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・依存関係・実行条件。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/dextune/status/2123000768160727350"]
fetched_at: "2026-12-23T22:07:27.927004+00:00"
---

# Macad|3D

## 出来ること

- 模型の設計・配置、透視図の出力、印刷・レーザー切断・切削・フォトエッチング用の元データ生成。公式READMEが説明する機能で、加工結果の再現性は未確認。

## 目的・背景

- 模型製作愛好家向けの無料オープンソース3D設計プログラム。模型製作に特化した作業手順を提供する。

## 依存関係

- .NET、C#、C++/CLI、OpenCASCADE Technology（OCCT）を使用。restoreでNuGetの依存関係を更新し、OCCTのビルド済みパッケージを取得する。

## 実行条件

- ソースからの開発にはVisual Studio 2026 Community Editionと、.NET Desktop、C++ Desktop、.NET 10、C++/CLIの各対応コンポーネントが必要とREADMEに記載。配布版の実行条件はREADMEに記載なし。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. 必要なVisual Studioコンポーネントを用意する。
2. リポジトリのScriptConsole.cmdを起動する。
3. restoreを実行する。
4. build allを実行する。必要に応じてallをdebugまたはreleaseに変更する。
5. 任意でtest allを実行する。
独自ビルドのOCCTを使用する場合はocct config <pathToOcct>、既定パッケージに戻す場合はocct config packageを使う。

## 変更履歴

- 2026-12-23: 初回登録
