---
name: "Grok Bot Team Bots: チーム共有・権限・学習の仕組み"
genre: "article"
url: "https://docs.grok.com/grok-bot/team-bots"
published: "2026-11-23"
flags: ["unverified"]
risk_notes: "Team Botsの利用にはTeamまたはEnterpriseプランと、チーム内の別ユーザー1人以上が必要と記載。共有コネクタでは利用者が連携アカウントとして操作できるため、機密情報のないアカウントのみ共有するよう公式が注意している。個別の環境での動作は未確認。"
type: "article"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/twryunosuke/status/2136970963732640180"]
fetched_at: "2026-12-27T10:18:38.805883+00:00"
---

# Grok Bot Team Bots: チーム共有・権限・学習の仕組み

## テーマ

- Grok BotのTeam Botをチームで共有する方法と、権限・共有メモリ・接続アプリの運用。

## 著者の主張

- 公式ドキュメントは、Team Botをチーム共通の業務用Botとして説明し、Grok Bot、Slack、Microsoft Teams、会議で利用できるとしている。Botの作成・共有にはTeamまたはEnterpriseプランとチーム内の別ユーザー1人以上が必要。Collaboratorが教えた内容は提案として保存され、OwnerまたはManagerが承認・却下できる。公式は、Botごとに役割を一つに絞ること、共有相手全員が使ってよいアプリ・シークレット・ファイルだけを追加すること、共有アカウントに機密情報を置かないことを推奨している。

## 裏取り・注意点

- 公式ページに作成条件、役割ごとの権限、学習内容の承認、利用場所ごとのコンピューター・アカウント利用の違いが記載されている。共有チャットではBot所有者が追加したアプリとシークレットを使い、共有コネクタを使う場合はBotに話しかけた人がそのアカウント経由で変更操作を行えると説明されている。これらは公式資料の説明であり、個別環境での動作を独立検証した結果ではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [Team Bots — SpaceXSI Docs](https://docs.grok.com/grok-bot/team-bots)

## 変更履歴

- 2026-12-27: 初回登録
