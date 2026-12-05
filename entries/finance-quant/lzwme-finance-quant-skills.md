---
name: "Finance Quant Skills"
genre: "finance-quant"
url: "https://github.com/lzwme/finance-quant-skills"
repo: "lzwme/finance-quant-skills"
license: "unknown"
stars: 517
language: "Python"
created: "2026-03-25"
updated: "2026-11-10"
forks: 89
open_issues: 0
commits_30d: 7
commit_cadence: "weekly"
commits_90d: 9
size_kb: 4642
archived: false
flags: ["unverified"]
risk_notes: "READMEには取引下单に対応するMiniQMTや各データ接続の利用条件が記載されていますが、対象バージョンごとの条件や実用・再現性は未確認です。ライセンスはREADMEがMITと記載する一方、取得済みのGitHub測定値ではunknownです。回测・分析は将来の利益を示すものではありません。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/Edmils66/status/2129145755109589418"]
fetched_at: "2026-12-05T12:18:27.875427+00:00"
---

# Finance Quant Skills

## 出来ること

- 金融量化取引向けのAgent Skillsをまとめたリポジトリです。READMEはデータ取得、バックテスト、戦略開発、金融データ分析、取引フレームワーク文書の参照などの用途を挙げ、各Skillは独立したフォルダーに置かれると説明しています。Skillsの対応範囲や効果はREADME記載の説明です。

## 目的・背景

- 量化戦略の開発、金融データ分析、取引フレームワーク文書の参照をエージェントが行うためのSkillsを提供します。READMEによるとAgent Skills標準に基づき、指示・スクリプト・リソースを含む構成です。

## 依存関係

- READMEには、Python系の量化ツールやデータ接続のSkillが列挙されています。接続先によってCookie、Token、専用クライアントが必要との記載がありますが、リポジトリ全体の依存パッケージ一覧や各Skillのバージョン条件はREADMEから確認できません。

## 実行条件

- READMEにある導入方法は、Claude CodeのPlugin marketplace、npx skills、Codex CLIのPlugin marketplace、および複数エージェント間でSkillsディレクトリを共有するシンボリックリンク/Junction設定です。データ接続によってCookie、Token、クライアントが必要と記載されています。詳細なOS・バージョン別の互換条件は不明です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Claude Codeでは ` /plugin marketplace add lzwme/finance-quant-skills ` の後に ` /plugin install quant-skills@finance-quant-skills ` または ` /plugin install quant-docs@finance-quant-skills ` を実行します。npx skillsでは `npx skills add lzwme/finance-quant-skills`、Codex CLIでは `codex plugin marketplace add lzwme/finance-quant-skills` の後、Codexの `/plugins` 画面でインストールする手順がREADMEに記載されています。READMEは別途、Linux/macOSの `ln -s` とPowerShellの `New-Item -ItemType Junction` によるSkillsディレクトリ共有例も示しています。

## 変更履歴

- 2026-12-05: 初回登録
