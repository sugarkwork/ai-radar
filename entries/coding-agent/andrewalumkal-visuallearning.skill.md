---
name: "VisualLearning.Skill"
genre: "coding-agent"
url: "https://github.com/andrewalumkal/VisualLearning.Skill"
repo: "andrewalumkal/VisualLearning.Skill"
license: "MIT"
stars: 315
language: "HTML"
created: "2026-10-16"
updated: "2026-10-23"
forks: 53
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 11
size_kb: 89
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/0xGky/status/2136759423582237002"]
fetched_at: "2026-12-26T10:46:36.130433+00:00"
---

# VisualLearning.Skill

## 出来ること

- READMEによると、手順を追って説明する章立て・ナレーション付きアニメーションと、共通モデルを複数の表示で探索できるインタラクティブ教材を作るスキル。READMEは、字幕、再生位置操作、速度変更、章ボタン、各ステップ後の一時停止、操作部品や要素への平易なツールチップを機能として挙げている。

## 目的・背景

- 任意の題材について、相互作用する要素や順序立った過程を含むビジュアル解説をAIエージェントに作成させるための手順を提供する。READMEは、作成前に確認した情報源と複数の案を提示し、利用者が選んでから作成すると説明している。

## 依存関係

- READMEによれば、エージェントにはファイルの読み書き、ウェブ検索、HTML作成の能力が必要。操作可能なブラウザーとサブエージェントを起動する能力があると、確認やレビューを強化できる。

## 実行条件

- スキル対応ツールでは、スキルを読み込む場所にフォルダーを配置する。非対応ツールではSKILL.mdを指示として渡し、assets/を隣に置く。READMEはClaude Code向けに個人またはプロジェクトのskillsフォルダーへcloneする手順、Claude.ai向けにSKILL.mdとassets/を含むzipをカスタムスキルとしてアップロードする手順を記載している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のClaude Code向け例: `git clone https://github.com/andrewalumkal/VisualLearning.Skill.git ~/.claude/skills/visual-learning`。導入後、エージェントに題材を指定してビジュアル解説を依頼する。READMEにはKafkaのコンシューマーグループ再調整などの依頼例がある。

## 変更履歴

- 2026-12-26: 初回登録
