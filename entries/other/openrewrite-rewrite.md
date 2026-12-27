---
name: "OpenRewrite"
genre: "other"
url: "https://github.com/openrewrite/rewrite"
repo: "openrewrite/rewrite"
license: "Apache-2.0"
stars: 4053
language: "Java"
created: "2020-05-12"
updated: "2026-12-27"
forks: 632
open_issues: 329
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 199022
archived: false
flags: ["unverified"]
risk_notes: "READMEによると、フレームワーク、パーサー、レシピは階層型ライセンスモデルで提供される。追加言語向けのパーサーと基本レシピにはModerne Source Available License、独自レシピには商用ライセンスが必要な場合がある。個別コンポーネントの利用条件はライセンス資料で確認が必要。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/AKhomssi/status/2136895822306394406"]
fetched_at: "2026-12-27T03:31:19.758746+00:00"
---

# OpenRewrite

## 出来ること

- ソースコード向けの自動リファクタリングエコシステム。一般的なフレームワーク移行、セキュリティ修正、スタイル統一などのレシピを実行でき、レシピのカスタマイズや独自作成も可能。READMEはJava、Kotlin、Groovy、JavaScript/TypeScript、Python、C#向けのパーサーと基本レシピに言及している。

## 目的・背景

- 技術的負債の解消を支援し、リポジトリ単位のコード移行・修正を自動化することを目的としている。READMEは、通常は数時間から数日かかる作業を短縮できると説明しているが、この効果はREADMEの記述であり独立検証ではない。

## 依存関係

- READMEだけでは、利用時の具体的な依存関係やバージョン要件を確認できない。

## 実行条件

- Java向けにはGradleプラグインまたはMavenプラグインで、単一リポジトリに一度に1つのレシピを実行できるとREADMEに記載。具体的なJDK・ビルドツールのバージョン要件はREADMEに記載なし。

対応言語: READMEにパーサーと基本レシピが記載されている言語はJava、Kotlin、Groovy、JavaScript/TypeScript、Python、C#。追加言語向けの提供はModerne Source Available Licenseの条件が適用される場合がある。（出典: https://github.com/openrewrite/rewrite）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEが案内するquickstart guideを参照し、対象リポジトリでレシピを実行する。README内には具体的なコマンド手順は記載されていない。

## 変更履歴

- 2026-12-27: 初回登録
