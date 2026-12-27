---
name: "StrykerJS"
genre: "eval"
url: "https://github.com/stryker-mutator/stryker-js"
repo: "stryker-mutator/stryker-js"
license: "Apache-2.0"
stars: 3552
language: "TypeScript"
created: "2016-02-12"
updated: "2026-12-27"
forks: 345
open_issues: 194
commits_30d: 14
commit_cadence: "weekly"
commits_90d: 51
size_kb: 140350
archived: false
flags: ["unverified"]
risk_notes: "READMEではOSや必要なNode.jsの具体的なバージョンは確認できない。小規模プロジェクト向けの例として案内されているため、他の規模・構成での実用性は未確認。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/AKhomssi/status/2137322645481734180"]
fetched_at: "2026-12-27T23:27:36.400929+00:00"
---

# StrykerJS

## 出来ること

- ミューテーションテストを実行するJavaScript向けツール。READMEは公式サイトに機能紹介と対応ミューテーターの一覧を案内している。

## 目的・背景

- 元投稿は、コード生成後の品質確認に使う自動テスト手段の一つとしてStrykerによるミューテーションテストを紹介している。

## 依存関係

- READMEの小規模プロジェクト向け例では、開発依存として `@stryker-mutator/core` をpnpmで追加する。

## 実行条件

- READMEの小規模プロジェクト向け例では `npx stryker run` を実行する。デフォルトでテストコマンドに `npm test` を使い、`lib` と `src` ディレクトリ内のファイルをミューテーション対象として検索する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の小規模JavaScriptプロジェクト向け例：

```sh
pnpm add --save-dev @stryker-mutator/core
npx stryker run
```

既定値や設定の詳細は公式のGetting StartedおよびConfigurationを参照。

## 変更履歴

- 2026-12-27: 初回登録
