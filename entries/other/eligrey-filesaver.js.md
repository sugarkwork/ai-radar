---
name: "FileSaver.js"
genre: "other"
url: "https://github.com/eligrey/FileSaver.js"
flags: ["unverified"]
risk_notes: "READMEのブラウザー対応表には古いバージョンを含む。現行環境での対応状況は不明。ライセンスは提供された情報では不明。投稿にある文書検索機能はFileSaver.jsのREADMEでは確認できない。 GitHub APIでライセンスを確認できていません。"
repo: "eligrey/FileSaver.js"
stars: 21944
forks: 4266
open_issues: 214
size_kb: 356
language: "JavaScript"
created: "2011-07-15"
updated: "2023-03-01"
archived: false
license: "unknown"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-20"
first_seen: "2026-12-20"
sources: ["https://x.com/AKhomssi/status/2134728289944248788"]
fetched_at: "2026-12-20T21:02:46.956628+00:00"
---

# FileSaver.js

## 出来ること

- Blob、File、URLをsaveAsで保存する。ファイル名を指定でき、UTF-8のcharsetを持つBlobではautoBomでBOMを付与できる。

## 目的・背景

- クライアント側で生成したテキストや画像などの保存に使う。READMEはサーバー由来のファイルにはContent-Dispositionを先に試すことを推奨している。

## 依存関係

- READMEの対応表では多くのブラウザーで追加依存なし。Firefox 20未満、Opera 15未満、Safari 6未満にはBlob.jsを記載。TypeScriptの型定義は@types/file-saverで別途導入できる。

## 実行条件

- ブラウザーのBlob対応や保存動作に制約がある。READMEによるとiOSではユーザー操作イベント内でsaveAsを呼び出す必要がある。大容量ファイルではBlobのサイズ制限とRAMに注意。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. npm install file-saver --save を実行する。
2. import { saveAs } from 'file-saver'; で読み込む。
3. const blob = new Blob(['Hello, world!'], {type: 'text/plain;charset=utf-8'}); を作成する。
4. saveAs(blob, 'hello world.txt'); を呼び出す。

## 変更履歴

- 2026-12-20: 初回登録
