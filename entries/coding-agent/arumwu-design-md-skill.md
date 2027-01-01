---
name: "design-md"
genre: "coding-agent"
url: "https://github.com/arumwu/design-md-skill"
repo: "arumwu/design-md-skill"
license: "MIT"
stars: 72
language: "unknown"
created: "2026-07-12"
updated: "2026-07-12"
forks: 0
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 503
archived: false
flags: ["unverified"]
risk_notes: "READMEでは、詳細なデザイン資料は別リポジトリ voltagent/awesome-design-md にあり、このリポジトリは索引とワークフローを提供すると説明されています。投稿文にある「9つのライブラリ」や個別機能の主張は、添付READMEでは確認できません。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/beautysheep1/status/2138002615732490294"]
fetched_at: "2027-01-01T12:10:17.433582+00:00"
---

# design-md

## 出来ること

- READMEによると、74ブランドの索引からムードや主色を手がかりにブランドを選び、別リポジトリの該当するDESIGN.mdを読み込んで、色の役割、文字尺度、コンポーネント、エレベーションをUI生成の仕様として使うエージェントスキルです。Claude Code、Claude Agent SDK、OpenClaw、およびSKILL.md形式のスキルを読み込むエージェントランタイムを対象として記載しています。

## 目的・背景

- 作者は、コーディングエージェントが既定で似た汎用的な配色に寄りやすく、適切なDESIGN.mdを選ぶ手間があるとして、ブランド索引と選択手順を用意したと説明しています。これはREADMEに記載された作者の目的であり、生成品質の独立評価ではありません。

## 依存関係

- 詳細なデザインシステム資料は voltagent/awesome-design-md にあり、READMEはそのリポジトリを一度cloneする手順を掲載しています。SKILL.md単体の索引・手順と、別リポジトリに置かれるDESIGN.md等の資料を区別してください。READMEに記載のない追加依存関係は確認できません。

## 実行条件

- READMEにはClaude CodeおよびOpenClaw向けの配置先と、他のランタイムではSKILL.mdをランタイムが検出する場所に置く方法が記載されています。OpenClawではスキルをセッション開始時に読み込むため、インストール後にセッションを再起動する手順が案内されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. README記載の手順でSKILL.mdをClaude CodeまたはOpenClawのスキル配置先へコピーする。2. awesome-design-mdをcloneし、READMEが示す場所に置く。3. エージェントにLinearやStripeなどのブランドを指定してUIを依頼する。4. 索引からブランドを選び、該当するDESIGN.mdの色・文字・コンポーネント・エレベーションを参照させる。

## 変更履歴

- 2027-01-01: 初回登録
