---
name: "xeokit-sdk"
genre: "other"
url: "https://github.com/xeokit/xeokit-sdk"
repo: "xeokit/xeokit-sdk"
license: "AGPL-3.0"
stars: 971
language: "HTML"
created: "2018-12-01"
updated: "2026-12-07"
forks: 336
open_issues: 185
commits_30d: 6
commit_cadence: "weekly"
commits_90d: 12
size_kb: 2615721
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性。"
type: "repo"
added: "2026-12-13"
first_seen: "2026-12-13"
sources: ["https://x.com/dextune/status/2121416072238698923"]
fetched_at: "2026-12-13T01:25:59.272460+00:00"
---

# xeokit-sdk

## 出来ること

- ブラウザーで高詳細・高精度の3DエンジニアリングモデルやBIMモデルを表示するJavaScript SDK。Viewerとプラグインを使ってビューアをカスタマイズ・拡張できる。READMEではXKTのほか、CityJSON、glTF、LAZ、OBJを読み込む例が挙げられている。

## 目的・背景

- 独自のブラウザーBIMビューアを開発し、プラグインで機能を拡張する用途。READMEは、IFCから事前変換したXKTモデルを表示する例を示す。

## 依存関係

- npmパッケージは `@xeokit/xeokit-sdk`。READMEのコード例では、SDKのES moduleビルドをjsDelivrから読み込む。

## 実行条件

- READMEによると、パッケージにはES moduleビルドが含まれ、現代的なブラウザーとバンドラーで動作する。ES5/UMDおよびCommonJSビルドは含まれず、`require()` を使うプロジェクトでは `import` に変更する必要がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順: `npm i @xeokit/xeokit-sdk` でインストールする。HTMLにcanvas要素を置き、`Viewer` と `XKTLoaderPlugin` を読み込んでインスタンスを作成し、`xktLoader.load({ id: "myModel", src: "Duplex.xkt" })` でXKTモデルを読み込む。READMEはIFCモデルを事前にXKTへ変換する例を説明している。

## 変更履歴

- 2026-12-13: 初回登録
