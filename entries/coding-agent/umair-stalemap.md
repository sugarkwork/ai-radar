---
name: "stalemap"
genre: "coding-agent"
url: "https://github.com/Umair/stalemap"
flags: ["unverified"]
risk_notes: "READMEによるとCursor、Codex、OpenCodeへの実インストールは未試験。ベンチマーク結果は作者報告であり、独立検証は未実施。"
repo: "Umair/stalemap"
stars: 101
forks: 41
open_issues: 2
size_kb: 2221
language: "TypeScript"
created: "2026-10-19"
updated: "2026-12-01"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 22
commit_cadence: "monthly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/RealMarvelX/status/2122538023455719442"]
fetched_at: "2026-12-22T13:37:55.514505+00:00"
---

# stalemap

## 出来ること

- モデルの学習期限後に変更された依存パッケージのAPIを調べ、AGENTS.mdまたはCLAUDE.mdに変更点を記録する。編集後の型チェック結果と関連する変更情報をエージェントに返し、MCPのsearch_changesで変更点を検索できる。

## 目的・背景

- 学習時点の古いAPIをコード生成に使う問題への対処を目的とする。READMEでは型定義、リリースノート、オプションのアップグレードガイドを利用して変更点を抽出すると説明している。

## 依存関係

- CLIはnpxで実行する。編集時のガードはプロジェクト自身のtscを使用する。依存バージョンはnode_modulesまたはnpm、pnpm、yarn、bunのロックファイルから取得する。

## 実行条件

- JavaScript・TypeScriptプロジェクト向け。Claude Codeプラグインは最新のnpm版を使用する。Cursor、Codex、OpenCode用の設定生成機能はあるが、作者は実環境への導入未試験と記載している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- プロジェクトで `npx stalemap` を実行して変更点をプレビューする。`npx stalemap sync` で設定ブロックを書き込む。CI向けには `npx stalemap check` を使用する。Codex用設定を確認する場合は `stalemap setup --agent codex --dry-run` を使用する。

## 変更履歴

- 2026-12-22: 初回登録
