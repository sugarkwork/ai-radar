---
name: "Task Observer (One Skill to Rule Them All)"
genre: "coding-agent"
url: "https://github.com/rebelytics/one-skill-to-rule-them-all"
repo: "rebelytics/one-skill-to-rule-them-all"
license: "CC-BY-4.0"
stars: 4290
language: "Markdown"
created: "2026-02-15"
updated: "2026-12-23"
forks: 449
open_issues: 43
commits_30d: 87
commit_cadence: "daily"
commits_90d: 100
size_kb: 5856
archived: false
flags: ["unverified"]
risk_notes: "READMEの機能説明・利用報告は作者による記述で、独立した動作検証ではない。本文にある効果や連携実績の実用性・再現性は未確認。"
type: "repo"
added: "2026-12-29"
first_seen: "2026-12-29"
sources: ["https://x.com/GitTrend0x/status/2137511548037865937"]
fetched_at: "2026-12-29T01:49:33.347248+00:00"
---

# Task Observer (One Skill to Rule Them All)

## 出来ること

- 作業セッションを観察し、繰り返し現れる作業パターンから新しいスキル候補を見つけたり、利用者の修正・好み・不足を既存スキルの改善案にまとめたりするメタスキル。観察ログには対象スキルと提案内容を記録し、利用者がレビューして変更を承認する。READMEによると、対話形式のレビューでは変更ごとに承認し、定期レビューでは判断不要の観察をステージング用コピーに適用する。インストール済みスキルは利用者が更新版を導入するまで変更されない。

## 目的・背景

- 作者は、スキルが利用状況から自動的に改善されず固定化しやすい点を課題として挙げ、利用中の修正や繰り返しの摩擦を再利用可能なスキル改善につなげる方法としてTask Observerを説明している。小規模なスキル環境では組み込みメモリ機能や直接編集で足りる場合があり、作者自身も観察・レビューの価値はスキル数や利用量が増えるほど高まるとしている。これらはREADMEに記載された作者の説明。

## 依存関係

- README記載のCLI導入方法はVercelのskills CLI（`npx skills@1.8.1 add ...`）を使い、Node.jsが必要。配布物にはSKILL.md、references内の資料、12個の補助スクリプトが含まれる。SKILL.mdだけの導入も可能だが機能低下となり推奨されない、とREADMEに記載。

## 実行条件

- Claude Codeでは、READMEが案内する`references/environments.md`のsession-start hookと、同資料のactivation blockをCLAUDE.mdまたは利用環境相当の指示ファイルに設定する。READMEは、導入だけではdescription matchingによる起動が不足しやすいと説明している。Claudeアプリでは最新リリースの`.skill`バンドルをSettings → Customizeからアップロードする手順も記載。HermesおよびOpenclawへの統合成功は利用者報告としてREADMEに紹介されており、独立検証は確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Node.js環境では`npx skills@1.8.1 add rebelytics/one-skill-to-rule-them-all --skill task-observer`で導入し、全プロジェクト対象にする場合は`-g`を追加する。導入後、Claude Codeでは`references/environments.md`にあるsession-start hookとactivation blockを設定する。Claudeアプリでは最新リリースの`.skill`バンドルをSettings → Customizeからアップロードする。READMEは導入後に「Check that it actually runs」の確認も案内している。

## 変更履歴

- 2026-12-29: 初回登録
