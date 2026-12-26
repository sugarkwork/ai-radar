---
name: "Best Agent Skills"
genre: "coding-agent"
url: "https://github.com/LinklyAI/best-skills"
repo: "LinklyAI/best-skills"
license: "unknown"
stars: 869
language: "unknown"
created: "2026-08-11"
updated: "2026-12-26"
forks: 30
open_issues: 0
commits_30d: 34
commit_cadence: "daily"
commits_90d: 100
size_kb: 65879
archived: false
flags: ["unverified"]
risk_notes: "ランキングの集計・評価はリポジトリ作者の説明に基づきます。個々の掲載Skillの品質やランキングの妥当性を独立に検証したものではありません。GitHub API上のライセンス情報は不明ですが、READMEにはCC BY 4.0の表示があります。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/Chenfacai0/status/2132608824163156263"]
fetched_at: "2026-12-26T13:48:49.842754+00:00"
---

# Best Agent Skills

## 出来ること

- skills.sh、ClawHub、Tencent SkillHub、GitHub、Xなどの情報を集約したAgent Skillsのランキングを参照できます。READMEは、インストール数、7日間の動向、ソーシャル上の言及などを扱う9種類のランキングと、各リストの全件を含むCSVを案内しています。CSVの数値を独自に確認・再ランキングできると作者は説明しています。

## 目的・背景

- READMEによると、各Skill登録サービスのランキングはそれぞれのエコシステム内の情報に限られるため、複数の情報源を横断して比較できる一覧を作ることが目的です。ランキングの集約・評価方法は作者が公開するmethodologyを参照するよう案内されています。

## 依存関係

- READMEに明示されたリポジトリの実行時依存関係は確認できません。Skillとして導入する手順ではnpxを使用します。

## 実行条件

- CSVやランキングを閲覧する用途では、READMEに記載されたリンク先へのアクセスが必要です。エージェントから利用する方法として、URLを取得できるエージェントに https://linkly.ai/skills/llms.txt を読むよう指示する手順が掲載されています。READMEにはClaude Code、Codex、Cursor、OpenClawなどが例示されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ランキングをエージェントに参照させる場合は「Read https://linkly.ai/skills/llms.txt」と指示します。リポジトリをSkillとして導入する場合のREADME記載コマンドは `npx skills add https://github.com/LinklyAI/best-skills --skill best-skills` です。

## 変更履歴

- 2026-12-26: 初回登録
