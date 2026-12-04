---
name: "Baoyu Skills"
genre: "coding-agent"
url: "https://github.com/JimLiu/baoyu-skills"
repo: "JimLiu/baoyu-skills"
stars: 28106
forks: 3042
open_issues: 6
size_kb: 36772
language: "TypeScript"
created: "2026-01-13"
updated: "2026-11-20"
archived: false
license: "MIT"
commits_30d: 20
commits_90d: 24
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 実行条件。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/AIExplorerTim/status/2120366417157697769"]
fetched_at: "2026-12-01T09:48:54.010305+00:00"
---

# Baoyu Skills

## 出来ること

- AIエージェントの日常作業を支援する複数のスキルを提供します。READMEには、小紅書向け画像カード生成、インフォグラフィック生成などの用途と、レイアウト・スタイル・アスペクト比を指定する実行例があります。

## 目的・背景

- Claude CodeやCodexなどのAIエージェントで利用する、日常作業効率化のためのスキル集として紹介されています。

## 依存関係

- README記載の前提条件はNode.js環境と`npx bun`コマンドを実行できることです。

## 実行条件

- READMEには`npx skills add jimliu/baoyu-skills`による一括導入方法と、必要なスキルのディレクトリをプロジェクトの`.agents/skills`へコピーまたはシンボリックリンクするCodex向け手順があります。全スキルの一括導入はエージェントのコンテキスト負荷を増やすため、必要なものだけ導入するよう案内されています。

対応言語: インフォグラフィック生成の`--lang`オプションで指定可能な例として英語(en)、中国語(zh)、日本語(ja)などが記載されています。ほかのスキルや機能の対応言語はこのREADME抜粋からは確認できません。（出典: https://github.com/JimLiu/baoyu-skills）
日本語対応: インフォグラフィック生成は出力言語として日本語（ja）を指定可能。ほかのスキルでの日本語対応はREADME抜粋では不明です。（出典: https://github.com/JimLiu/baoyu-skills）

## 最短手順

- 前提条件を満たした環境で`npx skills add jimliu/baoyu-skills`を実行します。特定のスキルだけをCodexのプロジェクトで使う場合は、そのスキルのディレクトリを`<project>/.agents/skills/`に配置します。

## 変更履歴

- 2026-12-04: 初回登録
