---
name: "Carl Design"
genre: "agent-framework"
url: "https://github.com/LearnPrompt/carl-design"
repo: "LearnPrompt/carl-design"
license: "MIT"
stars: 136
language: "Python"
created: "2026-12-08"
updated: "2026-12-23"
forks: 17
open_issues: 0
commits_30d: 5
commit_cadence: "weekly"
commits_90d: 5
size_kb: 138468
archived: false
flags: ["unverified"]
risk_notes: "効果や「実プロジェクトで検証済み」といった説明はREADME上の作者の主張で、独立した動作確認はしていない。blender-4k-worldの記載はBlender 5.2+を指定した利用例を含む。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/cutetoxicguy/status/2132490802937151754"]
fetched_at: "2026-12-26T15:40:12.756835+00:00"
---

# Carl Design

## 出来ること

- READMEによると、色彩・ポスター制作、AI映画やアニメーションの演出、完成映像レビュー、動画の再吹き替え、音声演技、3D低ポリ資産とリギング、Blenderでの4K 3Dワールド制作などを扱うSkillを収録。例として、ai-film-directorは企画から分镜・音響設計・動画Promptまで、film-reviewはタイムコード付きの指摘と修正案を出すと説明されている。

## 目的・背景

- READMEでは、生成指示を書く前に視覚上の優先順位、色の役割、カメラ意図、演技や画面内の物理・物語の整合性を検討するためのSkill集と説明。内容は作者による位置づけと説明であり、独立検証済みの効果を示すものではない。

## 依存関係

- README記載の導入例は `npx skills add LearnPrompt/carl-design -g --skill '*' -a claude-code -a codex -y`。Skillごとの外部サービスやモデル依存条件はREADME抜粋だけでは網羅的に確認できない。

## 実行条件

- READMEはClaude CodeとCodex向けの導入例を掲載。blender-4k-worldの利用例は本機Blender 5.2以上を指定し、Colabでの分片レンダリングにも言及している。個別Skillの全実行条件はREADME抜粋だけでは確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の一括導入例: `npx skills add LearnPrompt/carl-design -g --skill '*' -a claude-code -a codex -y`。個別導入例として `npx skills add LearnPrompt/carl-design -g --skill blender-4k-world -a claude-code -a codex -y` がある。

## 変更履歴

- 2026-12-26: 初回登録
