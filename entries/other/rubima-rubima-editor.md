---
name: "rubima-editor（るびまエディタ）"
genre: "other"
url: "https://github.com/rubima/rubima-editor"
repo: "rubima/rubima-editor"
license: "unknown"
stars: 0
language: "CSS"
created: "2026-12-18"
updated: "2026-12-18"
forks: 0
open_issues: 6
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 2
size_kb: 116
archived: false
flags: ["unverified"]
risk_notes: "投稿では「バックエンド不要」と説明されていますが、添付READMEだけでは依存関係や実行条件の詳細を確認できません。ライセンスは取得済みメタデータで unknown です。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/KOF97AI/status/2137194479945921005"]
fetched_at: "2026-12-28T02:40:49.359079+00:00"
---

# rubima-editor（るびまエディタ）

## 出来ること

- Rubyist Magazine（るびま）の記事を、本番と同じ見た目でプレビューしながら執筆する静的Webエディタです。通常記事・地域Ruby会議レポート・インタビュー・書評の4種類のテンプレートと、安全なYAML frontmatter生成を備えます。リアルタイムのルールチェックとワンクリック自動修正、PC・タブレット・スマホ幅のプレビュー、画像のリサイズ・JPEG/WebP圧縮・EXIF除去、IndexedDBへの本文と画像の自動保存、本家リポジトリ構成のZIP書き出しに対応するとREADMEに記載されています。

## 目的・背景

- Rubyist Magazineの投稿体裁に沿った記事を、プレビューとチェックを使いながら編集するためのツールです。READMEは、CI必須チェック、表記統一指針、著者紹介や見出し、ベアURL等の検査を挙げています。投稿本文は中国語で同様の機能を説明していますが、添付READMEで確認できる対象はるびまの記事編集です。

## 依存関係

- READMEの開発手順は `npm install`、`npm run dev`、`npm test`、`npm run build` です。具体的な依存パッケージは添付READMEに記載されていません。

## 実行条件

- READMEは静的Webエディタと説明し、mainブランチへのpushでGitHub Pagesへ自動デプロイすると記載しています。ローカル開発手順としてNode.js/npmの利用が示されていますが、必要なバージョンは添付READMEにありません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ローカルで試す場合は、リポジトリで `npm install` の後に `npm run dev` を実行します。README記載の開発コマンドには `npm test` と `npm run build` もあります。

## 変更履歴

- 2026-12-28: 初回登録
