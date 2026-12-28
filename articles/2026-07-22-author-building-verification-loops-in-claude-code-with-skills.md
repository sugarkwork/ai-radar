---
name: "Building verification loops in Claude Code with skills"
genre: "article"
url: "https://claude.com/resources/articles/building-verification-loops-in-claude-code-with-skills"
published: "2026-07-22"
flags: ["unverified"]
risk_notes: "記事に記載された手順や機能の実用性・再現性は独立検証していない。Code Reviewは記事公開時点でresearch preview、Managed Agentsのrubricはbetaと記事に記載。"
type: "article"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/twryunosuke/status/2137113639777968360"]
fetched_at: "2026-12-28T08:41:48.966072+00:00"
---

# Building verification loops in Claude Code with skills

## テーマ

- Claude Codeで、繰り返し行う手動確認をスキルにまとめ、コード変更後の検証と修正を反復する仕組みを作る方法。

## 著者の主張

- 著者は、プロジェクト固有の確認手順をスキルに記述すれば、Claude Codeの各セッションで同じチェックを適用できると説明している。また、standalone、producing skillへのembedded、別スキルへのchained、GitHub ActionsでPRごとに実行する方法を紹介し、反復運用の自動化に役立つとしている。これは記事中の説明・主張であり、独立した効果測定ではない。

## 裏取り・注意点

- 記事には、繰り返し発生する修正・確認を文章化し、skill-creatorを使うかプロジェクトの.claude/skills/にSKILL.mdを作成する手順がある。新しいタスクでスキルを呼び出し、チェックが実行されることを確認して反復する流れも示されている。これらは記事そのものを出典とする手順で、個別プロジェクトでの実用性・再現性は未確認。記事はClaude CodeチームのメンバーDelba de Oliveiraによるもの。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Anthropic公式記事「Building verification loops in Claude Code with skills」https://claude.com/resources/articles/building-verification-loops-in-claude-code-with-skills

## 変更履歴

- 2026-12-28: 初回登録
