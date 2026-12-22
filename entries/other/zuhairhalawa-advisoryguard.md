---
name: "AdvisoryGuard"
genre: "other"
url: "https://github.com/zuhairhalawa/AdvisoryGuard"
repo: "zuhairhalawa/AdvisoryGuard"
license: "MIT"
stars: 1216
language: "TypeScript"
created: "2026-10-26"
updated: "2026-12-21"
forks: 228
open_issues: 6
commits_30d: 65
commit_cadence: "daily"
commits_90d: 96
size_kb: 1535
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/RoundtableSpace/status/2135114333382234258"]
fetched_at: "2026-12-22T01:58:33.732984+00:00"
---

# AdvisoryGuard

## 出来ること

- READMEによると、GitHub Security Advisory／OSVレコードのJSONを編集前後で比較し、severityの削除やpackage名の変更など、確認を要する差分を表示するCLI。OSV JSON schemaでの検証、JSONとYAML入力、Gitオブジェクトから変更ファイルを比較するgit-diffモードも説明されている。READMEはオフライン動作、ファイルを変更しないこと、アドバイザリ内容中のコードを実行しないことも説明している。これらはREADME上の説明で、独立した動作検証ではない。

## 目的・背景

- 作者は、Webフォームでpackage名を修正した際にCVSS severity vectorが失われた事例を背景として挙げ、編集前後の差分を一定のルールで確認できる補助ツールとして説明している。

## 依存関係

- README記載ではNode.js 20以上が必要。実行時依存はOSV schema用のajvとYAML入力用のyamlの2つ。

## 実行条件

- README記載ではPure Node.jsで、ネイティブコードは不要。npmからの利用手順と、ソース取得後にnpm ci・npm run buildでビルドする手順が示されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Node.js 20以上の環境で、README記載の手順に従い `npm install --global advisoryguard` を実行し、`advisoryguard --help` でCLIを確認する。編集前後の比較は `advisoryguard diff before.json after.json`、単一ファイルの検証は `advisoryguard validate advisory.json`。

## 変更履歴

- 2026-12-22: 初回登録
