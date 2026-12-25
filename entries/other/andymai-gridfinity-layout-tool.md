---
name: "Gridfinity Layout Tool"
genre: "other"
url: "https://github.com/andymai/gridfinity-layout-tool"
repo: "andymai/gridfinity-layout-tool"
stars: 702
forks: 64
open_issues: 3
size_kb: 344976
language: "TypeScript"
created: "2026-01-08"
updated: "2026-12-25"
archived: false
license: "AGPL-3.0"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/hsianghui/status/2136293364773609661"]
fetched_at: "2026-12-25T11:35:52.368970+00:00"
---

# Gridfinity Layout Tool

## 出来ること

- 引き出し内にビンをドラッグ＆ドロップで複数段配置し、色分けされたレイアウトを3Dプレビューできる。パラメトリックなビンをSTLで、ベースプレートをSTL・STEP・3MFで書き出せる。印刷リストにはフィラメント量・時間・費用の見積もりが含まれる。スライス機能はなく、書き出したデータを別のスライサーで処理する。

## 目的・背景

- 3Dプリントするモジュラー収納システムGridfinityを使った引き出しレイアウトの計画用。ビン設計機能はGridfinity仕様の範囲に限られ、汎用CADの代替ではない。

## 依存関係

- READMEによると、brepjsがパラメトリックな3D形状とSTL書き出しを担い、OpenCascadeをWebAssemblyにコンパイルして利用する。Three.jsは3D表示に使われる。

## 実行条件

- ブラウザー版はWebGL対応ブラウザーが必要。ローカル開発にはNode.js 26以上とpnpm 11以上が必要とREADMEに記載。アカウントは必須ではなく、レイアウトは既定でブラウザー内に保存される。クラウド同期にはGoogleまたはGitHubでのサインインが必要で、共有と同期は任意。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ブラウザーで公式アプリを開き、引き出しレイアウトにビンをドラッグ＆ドロップして配置する。3Dプレビューで確認し、必要に応じてビンやベースプレートを設計・書き出す。印刷には書き出したファイルを別のスライサーに読み込む。

## 変更履歴

- 2026-12-25: 初回登録
