---
name: "Google Driveの索引からSkillsを呼び出す小さな始め方と、GitHub・Cloudflare MCP構築手順"
genre: "article"
url: "https://tetumemo.m-newsletter.com/posts/grok-bot-dots-chatgpt-claude-skills-management"
published: "2026-10-22"
flags: ["unverified"]
risk_notes: "unverified。ドライブ経由の手順と複数AIでの成功・比較結果は著者による報告で、独立した再現性や一般的な実用性は確認していない。記事内の構築キットは配布物として別途確認していない。"
type: "article"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/tetumemo/status/2130662483874705915"]
fetched_at: "2026-12-28T12:23:40.551321+00:00"
---

# Google Driveの索引からSkillsを呼び出す小さな始め方と、GitHub・Cloudflare MCP構築手順

## テーマ

- Google DriveにSkills索引とSkill本文を置き、ChatGPTやClaudeなどに索引をたどらせて手順を使う方法、およびGitHubとCloudflare Workersを使ったSkills用MCPの構築を紹介する記事。

## 著者の主張

- 著者は、索引ファイル1枚とSkill 1本をGoogle Driveに置き、AIに索引を探して読ませてからSkill全文に従わせる一文の依頼を行い、ChatGPTとClaudeの両方で成功したと報告している。さらに、GitHub上のSkillsをCloudflare Workersの読み取り専用MCP経由で複数のAIから呼び出す構成と、その構築キットを紹介している。

## 裏取り・注意点

- 記事本文にある手順はナレッジとして採用。ドライブ方式について著者は、Skill追加時に索引を更新する必要があること、参照先ファイルが別置きだと読めないこと、書き込み権限を与えた場合に誤変更・削除の可能性があることを挙げている。成功例、接続挙動、性能比較は著者の報告であり、独立実測や一般環境での再現性は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [記事本文（著者本人の一次資料）](https://tetumemo.m-newsletter.com/posts/grok-bot-dots-chatgpt-claude-skills-management)

## 変更履歴

- 2026-12-28: 初回登録
