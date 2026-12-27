---
name: "JsBarcode"
genre: "link-asset"
url: "https://github.com/lindell/JsBarcode"
repo: "lindell/JsBarcode"
license: "MIT"
stars: 5905
language: "JavaScript"
created: "2011-12-29"
updated: "2026-06-23"
forks: 1113
open_issues: 139
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 3668
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/awe0_io/status/2137043656989114782"]
fetched_at: "2026-12-27T18:58:41.589519+00:00"
---

# JsBarcode

## 出来ること

- JavaScriptでバーコードを生成します。READMEではCODE128、EAN/UPC、CODE39、ITF、MSI、Pharmacode、Codabar、CODE93を対応形式として列挙しています。ブラウザーではSVG、canvas、img要素を出力先にでき、Node.jsではcanvasまたはSVGの例が掲載されています。

## 目的・背景

- 買い物アプリで使える既成のUI部品を紹介する投稿の「バーコード」項目から案内されたリポジトリです。READMEはJsBarcodeをバーコード生成ライブラリとして説明しています。

## 依存関係

- READMEによると、Web利用時は依存関係なし。Node.jsのcanvas出力例では`canvas`、SVG出力例では`xmldom`を使っています。

## 実行条件

- JavaScript。ブラウザーまたはNode.jsで利用できます。READMEにはブラウザーでスクリプトを読み込む方法、npm/Bowerでの導入例、Node.jsでのcanvasおよびSVG出力例があります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。
素材ライセンス: JsBarcode のコードは MIT License。リポジトリの package.json も license を MIT と記載。対象は JsBarcode ソフトウェアであり、依存物や第三者素材のライセンス条件は確認していない。fetched_at: 2026-12-28（出典: https://github.com/lindell/JsBarcode/blob/master/MIT-LICENSE.txt）
商用利用: JsBarcode コードの使用・改変・配布・販売は許可されており、商用利用を含む。コードまたは実質的部分の複製物には著作権表示と許諾表示を含める条件がある。MIT License はソフトウェア利用条件であり、生成した作品や第三者素材への条件はここから推定しない。fetched_at: 2026-12-28（出典: https://github.com/lindell/JsBarcode/blob/master/MIT-LICENSE.txt）
クレジット表記: JsBarcode コードを含む全コピーまたは実質的部分に、著作権表示と許諾表示を含める必要がある。README はGitHubリポジトリへのスターと利用状況の共有も依頼しているが、MIT License本文の必須表示条件とは別。fetched_at: 2026-12-28（出典: https://github.com/lindell/JsBarcode/blob/master/MIT-LICENSE.txt）
対応ファイル形式: リポジトリの配布コードは JavaScript。README はブラウザー向け .min.js ファイル名を明記し、Node.js利用も案内している。形式情報に対応バージョンの明記は確認できず、READMEのファイル名を特定リリース版に結び付けていない。fetched_at: 2026-12-28（出典: https://github.com/lindell/JsBarcode）

## 最短手順

- ブラウザーではSVGなどの出力要素を用意し、JsBarcodeのスクリプトを読み込んで`JsBarcode("#barcode", "Hi!");`を呼び出します。形式や色、高さなどはオプションで指定できます。

## 変更履歴

- 2026-12-27: 初回登録
