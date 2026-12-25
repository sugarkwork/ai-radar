---
name: "comview"
genre: "other"
url: "https://github.com/rockorager/comview"
repo: "rockorager/comview"
stars: 283
forks: 22
open_issues: 2
size_kb: 1961
language: "Go"
created: "2026-05-14"
updated: "2026-11-27"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 1
commit_cadence: "stale"
flags: []
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
risk_notes: ""
sources: ["https://x.com/bkdgiffug/status/2133519827213910370"]
fetched_at: "2026-12-25T04:51:27.892766+00:00"
---

# comview

## 出来ること

- 標準入力の unified diff を端末で表示する。左右分割表示、ファイル内検索、変更箇所の移動、エディターでの位置を開く操作、コメントの追加・編集に対応するとREADMEに記載されている。コメントは `.comview/comments.json` に保存される。

## 目的・背景

- コード変更やパッチをブラウザーに移らず端末でレビューするためのツール。`comview watch` は `git diff` を再実行し、出力が変わると表示を更新する。`--` 以降には別の差分生成コマンドを指定できる。

## 依存関係

- READMEのインストール手順では Git と mise を使用する。GitHub PR の例では `gh` を使用する。その他のビルド依存関係は添付READMEに記載がない。

## 実行条件

- 端末で利用する。Git連携には Git が必要。対応OSや Go の必要バージョンは添付READMEでは不明。インストール先は `PREFIX` で指定できる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順に従い `git clone https://github.com/rockorager/comview.git`、`cd comview`、`mise run install` を実行する。対象リポジトリで `git diff | comview` と入力する。変更を監視する場合は `comview watch` を使う。

## 変更履歴

- 2026-12-25: 初回登録
