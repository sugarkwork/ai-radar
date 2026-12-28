---
name: "Papercraft Pattern Maker"
genre: "other"
url: "https://github.com/Jochem77/papercraft-pattern-maker"
repo: "Jochem77/papercraft-pattern-maker"
flags: ["unverified"]
risk_notes: "READMEではベータ版とされ、主にWindows上のChromeとEdgeでテスト済みと記載されています。Firefox、Safari、タッチ端末はテストが少なく、約5,000三角形を超えるモデルは展開が遅くなり細かいパーツが増える場合があります。"
stars: 15
forks: 0
open_issues: 0
size_kb: 1690
language: "HTML"
created: "2026-11-20"
updated: "2026-11-27"
archived: false
license: "GPL-3.0"
commits_30d: 0
commits_90d: 69
commit_cadence: "monthly"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/dextune/status/2130490113742549455"]
fetched_at: "2026-12-28T20:47:50.221961+00:00"
---

# Papercraft Pattern Maker

## 出来ること

- STL、OBJ、GLBの低ポリゴンモデルを読み込み、接着タブ、辺番号、折り線付きの型紙に自動展開できます。辺の切断・接合、面の色塗り、パーツ配置の調整に対応し、実寸PDFとカッティングプロッター向けSVGを出力できます。モデルと編集内容は`.papercraft.json`に保存できます。これらはREADMEに記載された機能で、独立した実機検証はしていません。

## 目的・背景

- 3Dモデルから印刷・組み立て用のペーパークラフト型紙を作成するツールです。READMEによると、モデルはブラウザー内で処理され、PC外へ送信されません。

## 依存関係

- READMEではNode.js以外に依存関係やビルドツールは不要とされています。実行時にthree.jsをjsDelivr CDNから読み込むため、3D表示には初回のインターネット接続が必要です。

## 実行条件

- READMEの手順では、`index.html`をChrome、Edge、Firefox、Safariなどの現代的なブラウザーで開きます。初回にthree.jsをCDNから読み込むためインターネット接続が必要です。READMEでは主にWindows上のChromeとEdgeでテストしたとし、Firefox、Safari、タッチ端末はテストが少ないとしています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `index.html`を現代的なブラウザーで開きます。
2. File → Open modelまたはCtrl+OでSTL、OBJ、GLBを読み込みます。2,000三角形を超えるモデルは、読み込み時に簡略化を選べます。
3. 必要に応じて辺を切断・接合し、色やパーツ配置を調整します。
4. Settingsで用紙、サイズ、タブを設定します。
5. PDFを実寸（100%）で印刷するか、SVGを出力します。Blenderを使う場合、READMEはDecimateモディファイアで低ポリ版を作る案を示しています。

## 変更履歴

- 2026-12-28: 初回登録
