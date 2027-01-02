---
name: "GitBook"
genre: "other"
url: "https://github.com/GitbookIO/gitbook"
repo: "GitbookIO/gitbook"
license: "GPL-3.0"
stars: 29170
language: "TypeScript"
created: "2014-03-31"
updated: "2026-12-31"
forks: 4023
open_issues: 32
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 374179
archived: false
flags: ["unverified"]
risk_notes: "READMEでは、セルフホスト可能なのは公開済みGitBookコンテンツのレンダリング部分と説明されている。セルフホスト版の保守・更新は利用者側の責任で、公式の保守・更新保証はない。コードを配布する場合はGPLv3に従いソースを公開する必要があり、非公開リポジトリでの利用には商用ライセンスが必要。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/0xclayo/status/2126314354060431783"]
fetched_at: "2027-01-02T03:53:43.136997+00:00"
---

# GitBook

## 出来ること

- チームの技術知識を管理するGitBookの公開コンテンツをレンダリングするオープンソースコード。公開済みGitBookのspaceをローカル開発インスタンスで開き、コード変更をブラウザーに反映できる。

## 目的・背景

- GitBookはチーム向けの技術知識管理プラットフォームとして紹介されている。このリポジトリはGitBookの公開コンテンツをレンダリングするコードを含む。

## 依存関係

- Node.js 22.3以上、Bun 1.2.15以上。依存関係のインストールにBunを使用する。

## 実行条件

- README記載のローカル開発手順は、リポジトリをcloneし、`nvm use`でプロジェクト指定のNode.jsを選択、`bun install`後に`bun dev`を実行する。ローカル開発インスタンスから公開済みGitBook spaceをブラウザーで開く。セルフホストでは公開コンテンツのレンダリング部分を運用できるが、信頼性と更新の維持は運用者側の責任。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `git clone https://github.com/gitbookIO/gitbook.git` → `nvm use` → `bun install` → `bun dev`。起動後、公開済みGitBook spaceをローカル開発インスタンス経由でブラウザーに表示する。

## 変更履歴

- 2027-01-02: 初回登録
