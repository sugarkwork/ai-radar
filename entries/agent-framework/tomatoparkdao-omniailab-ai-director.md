---
name: "OmniAiLab AI 影视导演"
genre: "agent-framework"
url: "https://github.com/tomatoparkdao/omniailab-ai-director"
repo: "tomatoparkdao/omniailab-ai-director"
license: "MIT"
stars: 180
language: "JavaScript"
created: "2026-09-28"
updated: "2026-10-16"
forks: 33
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 28
size_kb: 20950
archived: false
flags: ["unverified"]
risk_notes: "READMEの機能説明・対応環境・利用方法は配布者の記述であり、実用性や再現性は独立確認していない。"
type: "repo"
added: "2026-12-06"
first_seen: "2026-12-06"
sources: ["https://x.com/awe0_io/status/2129102426515116086"]
fetched_at: "2026-12-06T01:34:36.672010+00:00"
---

# OmniAiLab AI 影视导演

## 出来ること

- READMEによると、定稿脚本の解析から撮影スタイル、角色・道具・场景资产、分镜、视频提示词を経て制作物の生成・編集・書き出しまでを段階的に進めるSkill。写実・アニメーションに対応すると説明され、各段階に利用者の確認工程を設ける。

## 目的・背景

- 映画・映像制作における演出判断を構造化し、脚本解析から映像制作までを支援する創作システムとして説明されている。これらはREADME上の作者・配布者の説明であり、効果を独立に評価したものではない。

## 依存関係

- READMEは、Codex、Claude／Claude Code、WorkBuddy、OmniAiLabでの利用方法を記載している。依存関係の詳細は不明。

## 実行条件

- README記載の手順では、リポジトリ全体を各ツール用のSkillディレクトリ等へ配置し、新しい会話を開始して呼び出す。Codexではプロジェクト内に配置し、AGENTS.mdにSKILL.mdを読む指示を追加する方法が示されている。個別の実行環境要件は不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のWorkBuddy向け例：`git clone https://github.com/tomatoparkdao/omniailab-ai-director.git ~/.workbuddy/skills/omniailab-ai-director` でSkill全体を配置し、新しい会話で `$omniailab-ai-director 开始` と入力する。Codexではプロジェクトの `skills/omniailab-ai-director/` に配置し、AGENTS.mdに `影视制作任务：先读 skills/omniailab-ai-director/SKILL.md，并按其流程执行。` を追加して、新しい会話で呼び出す。

## 変更履歴

- 2026-12-06: 初回登録
