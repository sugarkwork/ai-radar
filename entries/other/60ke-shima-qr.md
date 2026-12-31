---
name: "Shima QR（拾码）"
genre: "other"
url: "https://github.com/60ke/shima-qr"
repo: "60ke/shima-qr"
license: "MIT"
stars: 35
language: "JavaScript"
created: "2026-12-06"
updated: "2026-12-11"
forks: 0
open_issues: 0
commits_30d: 9
commit_cadence: "weekly"
commits_90d: 9
size_kb: 3105
archived: false
flags: ["unverified"]
risk_notes: "投稿は「登録不要・広告なし」と述べるが、添付READMEだけでは確認できない。Chrome 116以降が必要。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/bkdgiffug/status/2138229108752482392"]
fetched_at: "2026-12-31T06:54:18.037839+00:00"
---

# Shima QR（拾码）

## 出来ること

- ツールバーから現在のWebページに表示されたQRコードを読み取り、スクロール後の再スキャンができます。共有するタブ・ウィンドウ・画面の静止フレーム、画像の選択・ドラッグ・貼り付け、カメラ映像からの読み取りにも対応します。HTTP/HTTPSの結果は新しいタブで開け、結果をコピーできます。サイトで許可を有効にすると、Webページ上のQR画像を右クリックして原文を表示・コピーできます。

## 目的・背景

- Webページや画像に表示されたQRコードを、スマートフォンで撮影せずChrome上で読み取る拡張機能です。

## 依存関係

- Manifest V3、ネイティブJavaScript、ローカルWebAssemblyデコーダーを使用するとREADMEに記載されています。追加依存関係の詳細は添付READMEからは確認できません。

## 実行条件

- Chrome 116以降。Chromeウェブストア版は開発者モード不要です。手動導入ではReleasesのZIPを展開するか、リポジトリの`extension/`をChrome拡張機能管理画面から読み込みます。カメラ読み取りにはカメラの許可が必要です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Chromeウェブストアから拡張機能を導入し、QRコードが見えるページでツールバーのShima QRを開きます。画面共有・画像・カメラを使う場合は、ポップアップ内で対象の入力方法を選択します。ページ内のQR画像を右クリックする機能は、対象サイトで設定を有効にしてアクセスを許可してから使います。

## 変更履歴

- 2026-12-31: 初回登録
