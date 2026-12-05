---
name: "GB Studio"
genre: "other"
url: "https://github.com/chrismaltby/gb-studio"
repo: "chrismaltby/gb-studio"
license: "MIT"
stars: 9479
language: "TypeScript"
created: "2019-04-17"
updated: "2026-12-03"
forks: 588
open_issues: 837
commits_30d: 9
commit_cadence: "weekly"
commits_90d: 24
size_kb: 205799
archived: false
flags: []
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
risk_notes: ""
sources: ["https://x.com/dextune/status/2120735303006933075"]
fetched_at: "2026-12-05T13:23:27.212519+00:00"
---

# GB Studio

## 出来ること

- READMEによると、GB StudioはGame Boy向けゲームを作るツール。Electron製のゲームビルダーアプリと、GBDKを使うCベースのゲームエンジンGBVMで構成される。CLIからGBDKプロジェクト、ROM、Pocketファイル、Webビルドを出力でき、ROM使用量レポートも表示できる。音楽エディターの単独Webアプリも案内されている。

## 目的・背景

- 公式READMEは、Mac、Linux、Windowsで利用できるレトロゲーム作成ツールと説明している。

## 依存関係

- ソースから実行する場合、READMEはNode.jsを必要条件として挙げ、現在の対応バージョンをNode 24 LTSと記載している。GBVMとGBDKも構成要素として記載されている。

## 実行条件

- ソース実行にはNode.js、Corepack、Yarnを使う。READMEの手順では、リポジトリ内で依存関係を取得して起動する。CLIの利用にもソースからのインストールが必要とされている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のソース実行手順: リポジトリで `corepack enable`、`yarn`、`npm run fetch-deps`、`npm start` を実行する。CLIは `npm run make:cli` と `yarn link` の後、例として `$(yarn bin gb-studio-cli) make:rom path/to/project.gbsproj out/game.gb` でROMを作成できる。`--usage` を付けるとROM使用量レポートを出力する。

## 変更履歴

- 2026-12-05: 初回登録
