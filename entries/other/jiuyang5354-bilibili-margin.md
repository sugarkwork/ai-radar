---
name: "映间 MARGIN"
genre: "other"
url: "https://github.com/jiuyang5354/bilibili-margin"
repo: "jiuyang5354/bilibili-margin"
license: "MIT"
stars: 1328
language: "TypeScript"
created: "2026-10-27"
updated: "2026-12-24"
forks: 85
open_issues: 6
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 41043
archived: false
flags: []
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
risk_notes: ""
sources: ["https://x.com/Ryrenz/status/2123326926999740485"]
fetched_at: "2026-12-24T22:00:59.429926+00:00"
---

# 映间 MARGIN

## 出来ること

- 公式READMEによると、Bilibiliのホーム、検索、動画、読書ページを再設計するブラウザー拡張。ホームと検索にはキーワード、UP主、再生数、長さによるフィルターがあり、無限読み込みにも対応する。動画ページはBilibiliのネイティブプレーヤー、弾幕、コメントを維持し、聆听模式（リスニングモード）では動画／弾幕表示とカバー／歌詞表示を切り替え、リアルタイムスペクトラムまたは波形を表示できる。足跡ページには日別の利用時刻や滞在時間のヒートマップがあり、設定と足跡データはローカルに保存してJSONで入出力できる。

## 目的・背景

- READMEは「给 B 站换一个更清晰的界面」（Bilibiliにより見やすいインターフェースを提供する）ことを掲げる。拡張は独立プロジェクトで、Bilibili公式製品ではないと明記されている。

## 依存関係

- 開発・ビルドにはNode.js 22を使用し、依存関係のインストールとビルドは `npm ci`、`npm run build`。READMEはページをTypeScript、CSS、Shadow DOMで実装すると記載している。

## 実行条件

- READMEではEdge、Chrome、Firefoxを対応ブラウザーとしている。Firefoxは140以上。Chrome／Edgeの開発版はChromium 111以上。Safariは未対応で、Brave、Opera、Vivaldi、ArcなどはChrome向け手順で導入できるが個別テストは未実施とされる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手動導入手順：GitHub Releasesから `margin.zip` をダウンロードして固定フォルダーに展開し、EdgeまたはChromeの拡張機能ページで開発者モードを有効にする。「読み込まれていない拡張機能を読み込む」を選び、`manifest.json` を含むフォルダーを指定してからBilibiliを開くか再読み込みする。FirefoxはREADMEが案内する公式アドオンストアから導入できる。

## 変更履歴

- 2026-12-24: 初回登録
