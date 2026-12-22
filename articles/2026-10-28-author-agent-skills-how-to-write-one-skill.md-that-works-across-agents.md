---
name: "Agent skills: how to write one SKILL.md that works across agents"
genre: "article"
url: "https://9io.ai/blog/agent-skills-guide"
published: "2026-10-28"
flags: ["unverified"]
risk_notes: "記事は2026-10-28時点の公式資料をまとめたものとしており、著者は製品を実機検証していないと明記している。各エージェントの仕様は更新される可能性があり、記事の手順による実用性・再現性は未確認。"
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/VoltableCom/status/2135264547154108423"]
fetched_at: "2026-12-22T07:09:50.618314+00:00"
---

# Agent skills: how to write one SKILL.md that works across agents

## テーマ

- 複数のコーディングエージェントでAgent Skillsを共有するためのSKILL.md構成、配置先の違い、作成とテストの手順。

## 著者の主張

- 著者は、仕様に沿った共通SKILL.mdを`.agents/skills/`に置き、Claude Code向けには`.claude/skills/`からリンクする方法を紹介している。また、descriptionでは主な用途を先頭に置き、トリガー確認には近似ケースを含む約20件のプロンプトを各3回試すよう勧めている。これらは記事中の著者の説明・推奨であり、独立した実測結果ではない。

## 裏取り・注意点

- 記事はSKILL.mdの必須項目を`name`と`description`と説明し、共有ディレクトリ例、Claude Codeへのシンボリックリンク例、スキル一覧での確認、プロンプトを使った評価手順を掲載している。OpenAIの公式資料でもCodexのskillフォルダとSKILL.md、Gemini CLI公式資料でも`.agents/skills/`エイリアス、GitHub公式資料でもCopilotの`.agents/skills/`が確認できた。AnthropicのClaude Code公式資料はskillsを`SKILL.md`で作り、関連時または`/skill-name`で呼び出すことを説明している。記事自身が製品を実機テストしていないと明記しており、掲載手順の再現性は未確認。

対応言語: 該当なし。記事が扱うのはSKILL.md形式とエージェント上の配置・運用手順であり、自然言語機能の対応言語を述べていない。（出典: https://9io.ai/blog/agent-skills-guide）
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事本文: https://9io.ai/blog/agent-skills-guide
OpenAI Codex skills公式資料: https://developers.openai.com/codex/skills/
GitHub Copilot CLI公式資料: https://docs.github.com/en/copilot/reference/copilot-cli-reference/cli-command-reference
Gemini CLI Agent Skills公式資料: https://geminicli.com/docs/cli/skills/
Claude Code skills公式資料: https://code.claude.com/docs/en/skills

## 変更履歴

- 2026-12-22: 初回登録
