---
name: "cli-kit"
genre: "other"
url: "https://github.com/benjilx/cli-kit"
repo: "benjilx/cli-kit"
license: "MIT"
stars: 50
language: "Python"
created: "2026-12-22"
updated: "2026-12-23"
forks: 2
open_issues: 0
commits_30d: 9
commit_cadence: "weekly"
commits_90d: 9
size_kb: 52394
archived: false
flags: []
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
risk_notes: ""
sources: ["https://x.com/KOF97AI/status/2135635670484021518"]
fetched_at: "2026-12-23T14:55:34.741274+00:00"
---

# cli-kit

## 出来ること

- 公式READMEによると、入力された文字だけで端末向けの進捗表示24種とエージェント向けスピナー23種を表示できる。Python（tqdmあり・なし）、Node.js、Plop 3/4、Shellでの使用例が掲載されている。

## 目的・背景

- CLIの進捗表示や処理中表示に使う、文字ベースの表示パターンをまとめて提供する。作者は、依存する画像資源や図形フォントなしで使えると説明している。

## 依存関係

- READMEではPythonの導入例としてpip、Node.jsの導入例としてnpmを案内。tqdm連携例もある。個々の依存パッケージや全依存関係の一覧は、提示されたREADME範囲では確認できない。

## 実行条件

- READMEにはPython 3.8以降、Python 3.9とNode 26でテストしたとの記載がある。Node.jsの最小対応版、OS別条件は記載を確認できない。パッケージはPyPI・npmには未掲載とREADMEが説明し、GitHubからのインストール手順を示している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Pythonでは `python3 -m pip install git+https://github.com/benjilx/cli-kit` の後、`from cli_kit import spin` と `with spin('searching', 'the docs', done='Found it'):` を使う例がある。tqdm連携は `from cli_kit import tqdm`、`tqdm(items, style='hearts')`。Node.jsは `npm install benjilx/cli-kit` 後に `track`、`spin`、`bar` をimportする例がある。

## 変更履歴

- 2026-12-23: 初回登録
