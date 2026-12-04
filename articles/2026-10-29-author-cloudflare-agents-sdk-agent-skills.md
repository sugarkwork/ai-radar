---
name: "Cloudflare Agents SDKのAgent Skillsをファイルから読み込む機能"
genre: "article"
url: "https://developers.cloudflare.com/changelog/post/2026-10-29-agent-skills-from-files/"
published: "2026-10-29"
flags: []
type: "article"
added: "2026-12-04"
first_seen: "2026-12-04"
risk_notes: ""
sources: ["https://x.com/ken5scal/status/2119580420136145228"]
fetched_at: "2026-11-28T04:12:08.553145+00:00"
---

# Cloudflare Agents SDKのAgent Skillsをファイルから読み込む機能

## テーマ

- Cloudflare Agents SDKでAgent Skillsをファイルとして扱う変更についてのリリースノート。

## 著者の主張

- Cloudflareの説明では、Computer Workspaceの`/workspace/.agents/skills/`に`SKILL.md`を含むフォルダーを置くと、エージェントは次のターンからスキルを利用でき、ビルドやデプロイは不要です。Workspace、R2バケット、コードの3種類のソースから読み込めます。

## 裏取り・注意点

- 記事には`skills.workspace()`と`skills.r2()`を使うコード例が掲載されています。また、`agents/skills`を直接使うコードには破壊的変更があり、`agents:skills`のVite import、`agents/skills/compile`、`SkillRegistry`、Thinkの`skillWorkspace`が削除され、`runner()`のimport先が移動したと説明されています。移行先としてAgents SDK v0.32.0、Think v0.23.0以降が案内されています。これらはCloudflareの資料に記載された仕様・移行情報であり、個別環境での動作確認を示すものではありません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [Cloudflare Changelog: Agents SDK: Agent Skills are files in your agent's Workspace](https://developers.cloudflare.com/changelog/post/2026-10-29-agent-skills-from-files/)

## 変更履歴

- 2026-12-04: 初回登録
