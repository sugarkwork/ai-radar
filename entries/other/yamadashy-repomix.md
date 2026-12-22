---
name: "Repomix"
genre: "other"
url: "https://github.com/yamadashy/repomix"
flags: ["unverified"]
risk_notes: "秘密情報の検出対象は既知の形式。外部AIへ送信する前に出力内容を確認する。"
repo: "yamadashy/repomix"
stars: 30047
forks: 1718
open_issues: 191
size_kb: 32863
language: "TypeScript"
created: "2024-07-13"
updated: "2026-12-20"
archived: false
license: "MIT"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/naka_1717/status/2134582081619677189"]
fetched_at: "2026-12-21T10:51:32.164141+00:00"
---

# Repomix

## 出来ること

- リポジトリをAI向けの単一ファイルにまとめる。ファイル別・全体のトークン数を表示し、対象の絞り込みやTree-sitterによるコード圧縮を指定できる。

## 目的・背景

- コードレビューやリファクタリング時に、複数ファイルの内容をAIへ渡しやすくする。

## 依存関係

- READMEはSecretlintによる既知の認証情報形式の検出と、Tree-sitterによる圧縮を説明している。CLIの利用例にはnpxがある。

## 実行条件

- CLIはnpxで実行できる。Homebrewの手順はmacOS/Linux向け。既定の出力はカレントディレクトリのrepomix-output.xml。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 対象ディレクトリで `npx repomix@latest` を実行する。対象を限定する場合は `repomix --include "src/**/*.ts,**/*.md"` を使う。生成ファイルを確認し、必要な部分をAIに渡す。

## 変更履歴

- 2026-12-22: 初回登録
