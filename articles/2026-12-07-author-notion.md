---
name: "Notionをエージェントの共有コンテキストとしてセットアップする公式ガイド"
genre: "article"
url: "https://developers.notion.com/prompts/setup"
published: "2026-12-07"
flags: ["unverified"]
risk_notes: "公式ガイドに記載された手順・説明を整理した記事。各AIクライアントでの再現性や、記載された効果は独立検証していない。"
type: "article"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/tetumemo/status/2138232410324308281"]
fetched_at: "2026-12-31T11:02:00.018296+00:00"
---

# Notionをエージェントの共有コンテキストとしてセットアップする公式ガイド

## テーマ

- Notion MCPを使い、複数のAIエージェントが参照できるユーザー管理のコンテキストと作業場所をセットアップする公式ガイド。

## 著者の主張

- Notionはエージェント間で共有する長期的なコンテキストの置き場になり、ユーザーが内容を確認・編集・管理できるとNotionは説明している。投稿者は、複数のAIに同じ説明を繰り返さないためのセットアップ例として8ページの画像を紹介している。

## 裏取り・注意点

- 公式ガイドで確認できる手順は、(1) Notion MCPを接続し認証を確認する、(2)「Shared context layer」または「Basic setup」を選ぶ、(3) Agent Operating Guideを作成してエージェント側のカスタム指示にガイド参照ルールを加える、(4) Shared context layerの場合は承認範囲に従って日次ループや既存コンテキスト・成果物・Skillsの保存を行う、(5) ガイドを更新して新しいチャットで参照を試す、という流れ。共有スペースへの保存、既存ガイドの変更、日次ループの作成などには別途確認を求める指示もある。公式資料の手順を確認したもので、各クライアントでの動作や投稿者の効果説明は独立実測していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Notion公式「Set up Notion for your agent」: https://developers.notion.com/prompts/setup

## 変更履歴

- 2026-12-31: 初回登録
