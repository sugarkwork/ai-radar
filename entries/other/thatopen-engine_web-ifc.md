---
name: "web-ifc"
genre: "other"
url: "https://github.com/ThatOpen/engine_web-ifc"
repo: "ThatOpen/engine_web-ifc"
license: "MPL-2.0"
stars: 1137
language: "TypeScript"
created: "2020-12-05"
updated: "2026-12-31"
forks: 309
open_issues: 74
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 283795
archived: false
flags: []
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
risk_notes: ""
sources: ["https://x.com/AKhomssi/status/2137928376912384341"]
fetched_at: "2027-01-01T00:06:31.316013+00:00"
---

# web-ifc

## 出来ること

- 公式READMEによると、web-ifcはJavaScriptライブラリで、IFCファイルの読み書きに対応する。モデルを開いてジオメトリやプロパティを読み取るためのAPI例も掲載されている。

## 目的・背景

- That Open Companyのプロジェクトの一部として、オープンなBIMアプリケーション開発の敷居を下げることを目指すとREADMEに記載されている。

## 依存関係

- 利用例ではnpmパッケージ「web-ifc」を使用する。独自ビルドにはNode.js 16以降、npm 7以降、Emscripten 4.0.23以降、CMake 3.18以降が必要とREADMEに記載されている。

## 実行条件

- npmからインストールして利用できる。READMEはブラウザーとNode.js向けのWebAssembly成果物を説明し、単体のC++ライブラリまたは実行ファイルとしても利用可能としている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのNode.js例では、`npm install web-ifc`の後、`IfcAPI`を生成して`Init()`を待ち、IFCファイルを読み込んで`OpenModel(data)`を呼び出す。使用後は`CloseModel(modelID)`でモデルを閉じる。

## 変更履歴

- 2027-01-01: 初回登録
