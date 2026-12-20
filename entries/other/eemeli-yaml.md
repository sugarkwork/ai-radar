---
name: "yaml"
genre: "other"
url: "https://github.com/eemeli/yaml"
repo: "eemeli/yaml"
license: "ISC"
stars: 1722
language: "TypeScript"
created: "2018-01-29"
updated: "2026-09-23"
forks: 205
open_issues: 57
commits_30d: 0
commit_cadence: "stale"
commits_90d: 1
size_kb: 9618
archived: false
flags: ["unverified"]
risk_notes: "X投稿で紹介された文書検索エンジンにおける、このリポジトリの具体的な役割や組み合わせ方は確認できていない。"
type: "repo"
added: "2026-12-20"
first_seen: "2026-12-20"
sources: ["https://x.com/AKhomssi/status/2134728289944248788"]
fetched_at: "2026-12-20T20:35:36.501135+00:00"
---

# yaml

## 出来ること

- YAML 1.1/1.2の解析と生成に対応し、コメントや空行を保持した編集もできるとREADMEに記載されています。APIはParse & Stringify、Documents、Lexer/Parser/Composerの各層を提供します。

## 目的・背景

- READMEでは、YAML向けのJavaScript実装ライブラリとして説明されています。X投稿の文書検索システムでの役割は確認できていません。

## 依存関係

- READMEには外部依存関係がないと記載されています。

## 実行条件

- Node.jsおよび現代的なブラウザーで動作するとREADMEに記載されています。付属型定義の最低対応TypeScriptバージョンは5.9です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の導入例は `npm install --save-exact yaml@next` または `deno add jsr:@eemeli/yaml` です。JavaScriptでは `import { parse, stringify } from 'yaml'` として、`parse('[ true, false, maybe, null, 3.14159 ]')` のように解析し、`stringify([true, false, 'maybe', null, 3.14159])` のようにYAML文字列を生成できます。

## 変更履歴

- 2026-12-20: 初回登録
