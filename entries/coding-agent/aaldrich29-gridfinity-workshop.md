---
name: "gridfinity-workshop"
genre: "coding-agent"
url: "https://github.com/aaldrich29/gridfinity-workshop"
flags: ["unverified"]
risk_notes: "README記載の手順・機能は未検証で、実用性と再現性は確認できていない。"
repo: "aaldrich29/gridfinity-workshop"
stars: 59
forks: 5
open_issues: 2
size_kb: 1591
language: "Python"
created: "2026-12-02"
updated: "2026-12-03"
archived: false
license: "MIT"
commits_30d: 7
commits_90d: 7
commit_cadence: "weekly"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/hsianghui/status/2135396027138273399"]
fetched_at: "2026-12-23T03:13:31.569363+00:00"
---

# gridfinity-workshop

## 出来ること

- 作者のREADMEでは、Claudeに自然言語で指定してGridfinityのビンやベースプレートを生成し、STLを受け取れるとしている。写真から工具の輪郭をトレースして専用ポケットを作る手順も説明されている。工具の輪郭をSVG/DXFで出力する機能や、印刷前の1:1紙面フィット確認も記載されている。これらはREADME上の説明であり、独立した動作確認はない。

## 目的・背景

- Claudeとの対話で、Gridfinity収納の寸法・仕切り・切り欠きなどを指定し、OpenSCADを使って3Dプリント用データを作るためのskill。写真上の工具をトレースして収納形状を作る用途も説明されている。

## 依存関係

- READMEによると、形状生成にはgridfinity_extended_openscadライブラリとOpenSCAD開発版を使う。両者は同梱されず、scripts/setup_env.shで取得する。Pythonパッケージもセットアップスクリプトが導入するが、個別のパッケージ名はREADMEに記載されていない。

## 実行条件

- README記載の要件はPython 3と、初回セットアップ時にopenscad.orgおよびgithub.comへ接続できること。Linux x86_64ではセットアップが自動化される。Windows/macOSではOpenSCAD開発版を手動で導入してOPENSCADを設定する必要があり、OpenSCAD 2021.01はライブラリに対して古すぎると説明されている。claude.aiまたはClaude desktopで使う場合はコード実行を有効にする。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Claude Codeでは`/plugin install gridfinity-workshop --marketplace aaldrich29/gridfinity-workshop`を実行する。Claude Code 2.1.275より古い場合、またはシェルから導入する場合は`claude plugin marketplace add aaldrich29/gridfinity-workshop`に続けて`claude plugin install gridfinity-workshop@gridfinity-workshop`を実行する。claude.aiまたはClaude desktopではPlugins → Add marketplace → Add from repositoryから`https://github.com/aaldrich29/gridfinity-workshop`をSyncし、プラグインをインストールしてコード実行を有効にする。写真から工具用ビンを作る例では、先にトレーシングマットを印刷し、工具を載せて撮影し、その写真をClaudeに送る。これらはREADMEに記載された手順で、実行確認はしていない。

## 変更履歴

- 2026-12-23: 初回登録
