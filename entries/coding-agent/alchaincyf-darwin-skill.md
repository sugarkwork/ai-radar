---
name: "darwin-skill"
genre: "coding-agent"
url: "https://github.com/alchaincyf/darwin-skill"
repo: "alchaincyf/darwin-skill"
license: "MIT"
stars: 7459
language: "HTML"
created: "2026-04-13"
updated: "2026-12-24"
forks: 744
open_issues: 0
commits_30d: 7
commit_cadence: "weekly"
commits_90d: 16
size_kb: 18009
archived: false
flags: ["unverified"]
risk_notes: "README記載の実行時間・品質改善・モデル間比較は作者による限定的な試行報告で、各条件につき実行回数が少なく、独立した再現確認は未確認。Windowsと豆包のGUI環境は未実測とREADMEに記載。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/GitTrend0x/status/2132438087057674303"]
fetched_at: "2026-12-26T19:02:37.026356+00:00"
---

# darwin-skill

## 出来ること

- Agent Skillのベースライン評価と反復改善を支援する。スキルあり・なしでタスクを実行し、独立エージェントによる盲検比較とスクリプトの裁定を使って、変更の保持または復元を判断する。体検、読評、実行評価、留出集検証、結果報告の手順も含む。

## 目的・背景

- READMEは、文書の見た目の評価だけではSkillを使った実際のタスク結果を評価できないという考えから、実行結果を基準にSkillを改善する方法を説明している。単一のSkillを編集対象とし、人の確認点を設け、根拠のある変更を実験する設計。

## 依存関係

- READMEで説明されている利用にはPython 3、対応するAgent Skill実行環境、独立したagent実行手段が関係する。gitリポジトリ内での実行を推奨するが必須ではなく、gitがない場合はスナップショットで復元すると記載。

## 実行条件

- GitHubから `npx skills add alchaincyf/darwin-skill` で導入する手順がある。体検は `python3 scripts/darwin.py check <skills-directory>` で実行。エージェント実行手段がない場合は体検・読評・明白な問題の修正に限られ、報告に「未実測」と記す。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `npx skills add alchaincyf/darwin-skill` で追加する。2. 対象Skillのテスト集と変更しない範囲を決める。3. 体検とベースライン実行を行う。4. 改善候補を変更し、独立エージェントの盲検評価とスクリプト裁定を行う。5. 留出集を確認し、人が差分・裁定・結果を確認する。READMEは通常1ラウンド、最大2ラウンドを既定として説明している。

## 変更履歴

- 2026-12-26: 初回登録
