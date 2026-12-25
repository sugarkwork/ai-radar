---
name: "Claude Codeの/clearと/compactの使い分け｜会話が長くなったときの片づけ方と使用量の確かめ方"
genre: "coding-agent"
url: "https://note.com/ltb_blessing/n/ne0659fe50021"
published: "2026-12-17"
flags: []
type: "article"
added: "2026-12-25"
first_seen: "2026-12-25"
risk_notes: ""
sources: ["https://x.com/kazuki_blessing/status/2133344282870435914"]
fetched_at: "2026-12-25T08:51:57.315912+00:00"
---

# Claude Codeの/clearと/compactの使い分け｜会話が長くなったときの片づけ方と使用量の確かめ方

## テーマ

- Claude Codeの長い会話を整理し、コンテキストと使用量の内訳を確認する方法。

## 著者の主張

- 熊田一貴氏は、別作業に移る際は /clear、同じ作業を続ける際は /compact を使い分ける方法を紹介。/context と /usage で状況を確認し、CLAUDE.md の整理、未使用MCPサーバーの無効化、計画の確認、依頼の具体化を勧めている。

## 裏取り・注意点

- 公式資料は /clear による会話のリセット、/compact による要約、/context による使用状況の確認を説明している。記事は /rename で名前を付け、後で /resume から戻る手順も紹介する。公式の200行は CLAUDE.md の目安であり、必須制限ではない。/usage のプラン別内訳と提案は Pro・Max・Ultra・Team・Enterprise が対象。公式によると内訳は当該マシンの履歴に基づく概算で、他端末や claude.ai の利用は含まれない。日本語での /compact 指示について記事は公式記載がないと述べており、非対応とは判断できない。unverified。実機での動作、節約効果、再現性は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 熊田一貴氏の[元記事](https://note.com/ltb_blessing/n/ne0659fe50021)（2026-12-17公開）。Anthropic公式の[Manage sessions](https://code.claude.com/docs/en/sessions)、[Commands](https://code.claude.com/docs/en/commands)、[Manage costs effectively](https://code.claude.com/docs/en/costs)、[Extend Claude Code](https://code.claude.com/docs/en/features-overview)。

## 変更履歴

- 2026-12-25: 初回登録
