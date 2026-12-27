---
name: "zk"
genre: "rag"
url: "https://github.com/zk-org/zk"
repo: "zk-org/zk"
license: "GPL-3.0"
stars: 2957
language: "Go"
created: "2020-12-23"
updated: "2026-12-22"
forks: 213
open_issues: 37
commits_30d: 9
commit_cadence: "weekly"
commits_90d: 40
size_kb: 1867
archived: false
flags: ["unverified"]
risk_notes: "READMEはWindows向け事前ビルド版について、コード署名がなく、一部バージョンでWindows Defender等が悪意あるものと判定した事例を記載し、Windowsでは自前ビルドを推奨している。投稿者が述べるチャット間の記憶保持やObsidian連携の具体的な設定・連携方法は、添付READMEでは確認できない。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/Chenfacai0/status/2137116778040041900"]
fetched_at: "2026-12-27T19:26:15.331833+00:00"
---

# zk

## 出来ること

- プレーンテキストのZettelkastenまたは個人Wikiを管理するコマンドラインツール。テンプレートからノートを作成でき、タグ・リンク・メンションを使った検索とフィルタリングに対応。Markdownの各種構文をサポートし、通常のMarkdownリンクやWikilinks、タグ、YAML frontmatterを扱える。READMEはチャット履歴の自動取り込みやAIとの連携機能を説明していない。

## 目的・背景

- 知識をプレーンテキストのノートとして蓄積・整理し、検索やリンクで再利用するためのツール。投稿者はチャットウィンドウを閉じた後も知識を引き継ぐ用途を述べているが、その用途を実現する具体的なAI連携方法はREADMEから確認できない。

## 依存関係

- ソースからビルドする場合はGo 1.21以降が必要。READMEはHomebrew、Nix、Alpine Linux、Arch Linux、MacPorts向けの導入方法と、macOS・Linux・Windows向けの事前ビルドバイナリを案内している。

## 実行条件

- 事前ビルドバイナリはmacOS、Linux、Windows向け。ソースからはリポジトリを取得して`make build`でビルドする手順が掲載されている。Windowsの事前ビルド版はコード署名がなく、一部バージョンがセキュリティツールに誤検知された事例がREADMEに記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Homebrewが使える環境では`brew install zk`。ソースからビルドする場合はGo 1.21以降を用意し、`git clone https://github.com/zk-org/zk.git`、`cd zk`、`make build`を実行する。

## 変更履歴

- 2026-12-27: 初回登録
