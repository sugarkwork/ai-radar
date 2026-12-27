---
name: "ZIZIYI Office"
genre: "other"
url: "https://github.com/baotlake/office-website"
flags: ["unverified"]
risk_notes: "READMEはGoogle Drive、Dropbox、OneDrive上のファイルを直接開く機能を記載していない。投稿のこの主張は確認できず、READMEの「文書は端末内で開かれ、編集・保存される」という説明との関係も不明。"
repo: "baotlake/office-website"
stars: 1533
forks: 204
open_issues: 23
size_kb: 122942
language: "TypeScript"
created: "2026-01-11"
updated: "2026-12-20"
archived: false
license: "AGPL-3.0"
commits_30d: 17
commits_90d: 23
commit_cadence: "weekly"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/bkdgiffug/status/2124923936529846507"]
fetched_at: "2026-12-27T15:35:09.156753+00:00"
---

# ZIZIYI Office

## 出来ること

- ブラウザー上で.docx・.xlsx・.pptx、旧形式の.doc・.xls・.ppt、PDFを開いて編集できる。文書の作成、印刷、別形式へのダウンロード、ページ画像への書き出しにも対応するとREADMEに記載。

## 目的・背景

- READMEでは、インストールやサインアップ、ファイルのアップロードなしにブラウザーでオフィス文書を扱えるツールとして紹介されている。文書は利用者の端末上で開き、編集・保存されるとの説明。

## 依存関係

- README記載の開発・ビルド要件はNode.js 22以降とpnpm。TanStack Start、ONLYOFFICE、x2t WASMを利用。

## 実行条件

- 利用者向けにはブラウザーで利用可能。READMEによると、Chrome・Edge（デスクトップ）では元ファイルへ直接保存でき、Safari・Firefox・モバイルブラウザーでは編集内容をブラウザー内に保持し、ファイルとして得るにはダウンロードする。開発時はNode.js 22以降とpnpmが必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: READMEは日本語を利用可能な言語の一つとして挙げている。具体的にどのUI・機能が日本語化されるかはREADMEに記載なし。（出典: https://github.com/baotlake/office-website）

## 最短手順

- 利用者はREADME記載の公式デモをブラウザーで開き、対象ファイルを開いて編集する。開発する場合はリポジトリを取得し、Node.js 22以降とpnpmを用意して `pnpm install`、`pnpm dev` を実行する。

## 変更履歴

- 2026-12-27: 初回登録
