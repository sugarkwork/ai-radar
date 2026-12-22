---
name: "Electron"
genre: "other"
url: "https://github.com/electron/electron"
repo: "electron/electron"
stars: 124440
forks: 17998
open_issues: 833
size_kb: 250207
language: "C++"
created: "2013-04-12"
updated: "2026-12-21"
archived: false
license: "MIT"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
flags: []
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/AKhomssi/status/2134882808057524531"]
fetched_at: "2026-12-21T13:34:46.192694+00:00"
---

# Electron

## 出来ること

- JavaScript、HTML、CSSを使ってmacOS・Windows・Linux向けのデスクトップアプリを開発できる。Electron Fiddleでは小規模な実験の実行やパッケージ化ができると公式READMEは説明している。

## 目的・背景

- Node.jsとChromiumを基盤に、Web技術でクロスプラットフォームのデスクトップアプリを開発するためのフレームワーク。READMEでは利用例としてVisual Studio Codeを挙げている。

## 依存関係

- ElectronはNode.jsとChromiumを基盤とする。公式READMEはアプリへの開発依存関係としてnpmでインストールする方法を推奨している。

## 実行条件

- README記載の配布対象はmacOS Ventura以降（Intel・Apple Silicon）、Windows 10以降（x64・arm64）、Linux（x64・arm64）。Linuxの対応範囲はChromiumとディストリビューション提供元の双方がサポートする版。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- アプリのディレクトリで `npm install electron --save-dev` を実行して開発依存関係に追加する。小規模な実験にはElectron Fiddleを利用できる。詳細はREADMEのInstallationおよびElectron Fiddleを参照。

## 変更履歴

- 2026-12-22: 初回登録
