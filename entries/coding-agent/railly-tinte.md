---
name: "Tinte"
genre: "coding-agent"
url: "https://github.com/Railly/tinte"
repo: "Railly/tinte"
license: "MIT"
stars: 641
language: "TypeScript"
created: "2023-10-12"
updated: "2026-11-17"
forks: 40
open_issues: 6
commits_30d: 0
commit_cadence: "stale"
commits_90d: 1
size_kb: 8746
archived: false
flags: ["unverified"]
risk_notes: "READMEに記載された機能・出力・API条件は作者側の説明であり、実用性や再現性は独立に確認していない。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/GitTrend0x/status/2135699538803302801"]
fetched_at: "2026-12-24T05:15:44.997295+00:00"
---

# Tinte

## 出来ること

- デザインシステムの設定からAgent Pluginを生成する。READMEによると、生成物にはSKILL.mdとtokens.cssが含まれ、同じ設定を抽出・コンパイル・lintで利用できる。また、テーマをshadcn/uiプリセットやVS Codeテーマ、複数のターミナル形式などへ変換する機能も説明されている。

## 目的・背景

- READMEでは、コーディングエージェントがブランドに沿ったUIを作るために、デザイントークンをAPIとして、構成ルールを指示として提供する方針を説明している。

## 依存関係

- READMEには開発用の依存関係インストール手順として `bun install` が記載されている。

## 実行条件

- READMEのQuick Startでは `bunx tinte` と `npx shadcn@latest` を使用する。その他の実行環境要件や各コマンドの対応バージョンはREADMEに明記されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の例では、`bunx tinte from --emit-script` でページ抽出用スクリプトを表示し、取得したスタイルJSONを `bunx tinte from --normalize <json>` で設定案に変換する。`bunx tinte build --plugin` でAgent Pluginを生成し、`bunx tinte lint <paths>` でトークンを迂回する色を検査する。

## 変更履歴

- 2026-12-24: 初回登録
