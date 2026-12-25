---
name: "JSON Forms"
genre: "other"
url: "https://github.com/eclipsesource/jsonforms"
flags: ["unverified"]
risk_notes: "JSON Schemaからのフォーム生成の詳細は添付READMEには明記されていない。利用者向けの対応自然言語・日本語対応は不明。"
repo: "eclipsesource/jsonforms"
stars: 2779
forks: 427
open_issues: 151
size_kb: 34311
language: "TypeScript"
created: "2015-02-13"
updated: "2026-12-24"
archived: false
license: "MIT"
commits_30d: 7
commits_90d: 37
commit_cadence: "weekly"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/AKhomssi/status/2136184636015321257"]
fetched_at: "2026-12-25T05:25:47.549521+00:00"
---

# JSON Forms

## 出来ること

- 複雑なフォームの開発を支援するプロジェクト。READMEではReactのVanilla・Material、Angular Material、VueのVanilla・Vuetifyの開発用実行例を案内している。公式サイトにドキュメント、作例、APIリファレンスへの導線がある。

## 目的・背景

- フォーム開発のコード量を減らすことを掲げる。READMEには導入用seedアプリ、移行ガイド、開発者向けビルド・テスト手順が用意されている。

## 依存関係

- リポジトリの開発環境ではNode.js 24系とpnpm 11以上を指定。依存関係はpnpm i --frozen-lockfileで導入する。seedアプリの手順ではnpm ciを使用する。

## 実行条件

- 開発用の対応Node.jsは24以上25未満。VS Code dev containerも利用可能。READMEによるとGitHub Actionsのビルド・テストはLinux、Mac、Windowsで実施される。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 導入例はgit clone https://github.com/eclipsesource/jsonforms-react-seed.gitでseedアプリを取得し、そのディレクトリでnpm ci、npm run startを順に実行する。

## 変更履歴

- 2026-12-25: 初回登録
