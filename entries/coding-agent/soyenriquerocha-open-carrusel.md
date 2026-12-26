---
name: "Open Carrusel"
genre: "coding-agent"
url: "https://github.com/soyenriquerocha/open-carrusel"
repo: "soyenriquerocha/open-carrusel"
license: "MIT"
stars: 550
language: "TypeScript"
created: "2026-04-15"
updated: "2026-12-10"
forks: 101
open_issues: 9
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 2
size_kb: 292
archived: false
flags: ["unverified"]
risk_notes: "投稿は複数のブランド運用業務を代替するツール群として紹介しているが、このリポジトリのREADMEで確認できる対象はカルーセルの作成・編集・書き出し。投稿にある包括的な業務代替や費用効果は確認できない。README記載の機能・手順は独立検証されていない。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/itsak1to/status/2132616692366704759"]
fetched_at: "2026-12-26T17:43:08.051615+00:00"
---

# Open Carrusel

## 出来ること

- READMEによると、Claude CodeとのチャットでInstagramカルーセルのHTML/CSSスライドを生成・編集し、スライドの並べ替えやテンプレート保存、ブランド設定、参考画像の利用ができる。Puppeteerで各スライドをPNGに書き出し、ZIPで取得する機能も記載されている。これはREADMEに記載された機能で、独立した動作確認はしていない。

## 目的・背景

- READMEは、カルーセル制作に時間がかかることや、既存ツール・テンプレート・手作業の制約を挙げ、ローカルでClaudeと対話しながら制作するアプリとして紹介している。

## 依存関係

- READMEに記載された主な構成要素は、Claude CodeとClaude CLI、Next.js 16、React 19、TypeScript 5、Tailwind CSS v4、Puppeteer（PNG書き出し用）。

## 実行条件

- READMEの推奨手順ではClaude Codeをインストールして認証し、リポジトリを開いて`/start`を実行する。手動手順では`npm run setup`、`npm run dev`を使う。Claude Codeなしでも静的スライドの編集と書き出しはできるが、アプリ内AIチャットにはClaude Codeが必要とREADMEに記載されている。初回はPNG書き出し用にPuppeteerが約300 MBのChromiumをダウンロードすると説明されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の推奨手順：Claude Codeをインストールして認証し、リポジトリをcloneしてClaude Codeで開き、プロンプトで`/start`を実行する。手動の場合はclone後に`npm run setup`、続けて`npm run dev`を実行する。

## 変更履歴

- 2026-12-26: 初回登録
