---
name: "Academic Presentations Skill"
genre: "coding-agent"
url: "https://github.com/Gabberflast/academic-pptx-skill"
repo: "Gabberflast/academic-pptx-skill"
license: "MIT"
stars: 1938
language: "unknown"
created: "2026-02-28"
updated: "2026-07-14"
forks: 182
open_issues: 5
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 210
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・依存関係・実行条件。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/HadiATG666/status/2133835758100418972"]
fetched_at: "2026-12-24T17:26:24.949478+00:00"
---

# Academic Presentations Skill

## 出来ること

- 学術・分析系プレゼンテーション向けの指針をClaudeに適用するSkill。各スライドのタイトルを要点を述べる完全文にする、状況・問題・解決の論理展開にする、タイトルだけを順に読んでもストーリーが伝わるか確認する、結果スライドに図表を1点置いて主要な発見を図表上に注釈する、借用した図には出典を記載して末尾にReferencesスライドを置く、Q&A中も表示する結論スライドで終える、といった方針を示す。

## 目的・背景

- 学術発表や分析的なプレゼンテーションで、見た目優先の構成ではなく、伝達と論旨を重視したスライド作成を支援する。READMEは、内容・論旨・デザイン基準をこのSkillが扱い、PPTXの技術的な生成はAnthropicの組み込みPPTX Skillが扱うと説明している。

## 依存関係

- README記載の利用要件は、ClaudeのSettings → Capabilitiesでコード実行とファイル作成を有効にすること。PPTXの技術的なファイル生成にはAnthropicの組み込みPPTX Skillと併用できるとREADMEにある。

## 実行条件

- READMEの手順は、リポジトリをZIPで取得し、claude.aiのCustomize → Skillsからアップロードして有効化するもの。コード実行とファイル作成を有効にする必要がある。READMEはClaudeでの利用方法を案内しており、他のエージェントでの動作条件は記載していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. GitHubでCode → Download ZIPから取得する。2. claude.aiのCustomize → SkillsでZIPをアップロードする。3. Skill一覧に表示されたことを確認して有効化する。4. コード実行とファイル作成をSettings → Capabilitiesで有効にし、学会発表や論文審査用のスライド作成を自然文で依頼する。

## 変更履歴

- 2026-12-24: 初回登録
