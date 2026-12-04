---
name: "Rewind for X"
genre: "other"
url: "https://github.com/yetone/rewind-for-x"
repo: "yetone/rewind-for-x"
license: "MIT"
stars: 426
language: "JavaScript"
created: "2026-11-09"
updated: "2026-11-10"
forks: 16
open_issues: 3
commits_30d: 12
commit_cadence: "weekly"
commits_90d: 12
size_kb: 2204
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/RoundtableSpace/status/2120135635524829335"]
fetched_at: "2026-11-28T21:35:37.531652+00:00"
---

# Rewind for X

## 出来ること

- Xのホーム画面で半分以上表示された投稿を記録して、拡張機能の画面から閲覧できます。投稿のキーワード検索、画像・動画・引用・リポストによる絞り込みに対応。画像内の文字も検索でき、この認識処理は本機上で行うとREADMEに記載されています。

## 目的・背景

- Xのホーム画面を更新すると見失いやすい投稿を、あとから見返せるようにするChrome拡張です。

## 依存関係

- 画像内文字の認識にはTesseract.js 7を使用し、認識データはjsDelivrからダウンロードしてIndexedDBに保存するとREADMEに記載されています。

## 実行条件

- Chrome拡張として利用します。README記載の導入方法はChromeウェブストアからのインストール、またはChromeの拡張機能ページで開発者モードを有効にして展開済みフォルダーを読み込む方法です。読み込み後、x.com/homeを開くか更新します。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Chromeウェブストアから拡張機能をインストールし、x.com/homeを開きます。保存した投稿はX画面右下のボタン、ツールバーアイコン、またはAlt+Shift+Rから開けます。

## 変更履歴

- 2026-12-04: 初回登録
