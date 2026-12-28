---
name: "Boris ChernyによるClaude Shipの紹介とobserve modeの提案"
genre: "article"
url: "https://x.com/bcherny/status/2124961488691740941"
published: "2026-11-23"
flags: ["unverified"]
risk_notes: "投稿本文の「直す役は承認もマージもしない」は公式記事の説明と食い違う。公式記事ではPR Stewardは承認・マージを行わない一方、Claude Approvalsはチームのポリシーに従って承認する。投稿者が示した個人開発向けの3段階手順は本人の提案であり、公式機能や効果として検証されたものではない。"
type: "article"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/naka_1717/status/2125560492605202889"]
fetched_at: "2026-12-28T23:05:42.354684+00:00"
---

# Boris ChernyによるClaude Shipの紹介とobserve modeの提案

## テーマ

- Claude ShipのPRレビュー・修正・承認の流れと、Claude Approvalsをobserve modeから始める提案。

## 著者の主張

- Boris Chernyは、Claude ShipをTeam・Enterprise向けのbetaとして紹介し、まず1つのGitHubリポジトリでApprovalsをobserve modeにして、信頼できるまで運用するよう提案している。投稿者は個人開発向けの応用案として、対象を1リポジトリに絞り、AIには承認判断と理由を書かせてマージは自分で行い、判断の食い違いを記録して決まりを更新する手順も述べている。この3段階は投稿者の提案。

## 裏取り・注意点

- Anthropicの公式記事は、Claude ShipをCode Review、PR Steward、Claude Approvalsで構成し、Claude Approvalsがリポジトリ内のチームポリシーに基づいて承認し、最初はobserve-only modeで使う方法を説明している。PR Stewardは承認・マージをしないと明記されているが、Claude Approvalsは条件を満たす変更を承認できるため、投稿本文の「直す役は承認もマージもしない」という記述は役割の区別が曖昧。利用対象はGitHubリポジトリのClaude Team・Enterpriseプラン。AnthropicはClaude Shipがバグや脆弱性等を見逃す可能性も明記している。投稿者の個人開発向け手順について、実用性や再現性の独立確認はない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 一次資料: [Boris Chernyの投稿](https://x.com/bcherny/status/2124961488691740941)、[Anthropic公式記事: Introducing Claude Ship](https://claude.com/resources/articles/introducing-claude-ship)。公式記事は2026-11-23公開。

## 変更履歴

- 2026-12-28: 初回登録
