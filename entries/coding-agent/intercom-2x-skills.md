---
name: "Fin 2x skills — incident-tools / five-whys"
genre: "coding-agent"
url: "https://github.com/intercom/2x-skills"
repo: "intercom/2x-skills"
flags: ["unverified"]
risk_notes: "投稿者は小規模なプロンプト等とのベンチマークで有用性を確認したと述べているが、READMEには比較条件や結果の詳細がなく、独立検証もしていない。手順の実用性・再現性は未確認。"
stars: 288
forks: 16
open_issues: 0
size_kb: 433
language: "Shell"
created: "2026-06-30"
updated: "2026-12-12"
archived: false
license: "MIT"
commits_30d: 8
commits_90d: 10
commit_cadence: "weekly"
type: "repo"
added: "2026-12-17"
first_seen: "2026-12-17"
sources: ["https://x.com/brian_scanlan/status/2120504366821974366"]
fetched_at: "2026-12-17T13:10:44.070802+00:00"
---

# Fin 2x skills — incident-tools / five-whys

## 出来ること

- 公式READMEによると、incident-toolsのfive-whysスキルは、影響から実行可能な根本原因までの因果関係を組み立て、各主張を一次資料と照合するfact-checker subagentと、因果のつながりを検証するcynic subagentを含む。

## 目的・背景

- Fin 2xチームが作成したClaude Codeスキルのマーケットプレイス。投稿者はfive-whysスキルをインシデントや障害の根本原因分析に使い、小規模なプロンプトや構造化されていない方法と比較したと述べている。この比較結果の詳細はREADMEで確認できない。

## 依存関係

- READMEの説明ではClaude Code向けのマーケットプレイスおよびプラグイン。個別スキルの追加依存関係はREADMEに記載がない。

## 実行条件

- READMEに記載された導入方法は、Claude Codeでマーケットプレイスを追加し、fin-2xのskill-toolsプラグインをインストールすること。five-whysが含まれるincident-toolsのインストールコマンドはREADMEに記載がない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のマーケットプレイス追加・プラグイン導入コマンドは `/plugin marketplace add intercom/2x-skills` と `/plugin install skill-tools@fin-2x`。これはskill-toolsの導入手順であり、five-whysを含むincident-toolsの具体的なインストール手順や分析手順はREADMEから確認できない。

## 変更履歴

- 2026-12-17: 初回登録
