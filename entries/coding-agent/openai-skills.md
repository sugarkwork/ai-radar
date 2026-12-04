---
name: "OpenAI Agent Skills"
genre: "coding-agent"
url: "https://github.com/openai/skills"
repo: "openai/skills"
license: "unknown"
stars: 29186
language: "Python"
created: "2025-11-25"
updated: "2026-10-28"
forks: 2074
open_issues: 298
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 2525
archived: false
flags: ["unverified"]
risk_notes: "READMEによると、このリポジトリはdeprecated。個別スキルのライセンスは各スキルのディレクトリ内で確認する必要があり、API情報ではリポジトリのライセンスはunknown。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/RealMarvelX/status/2120111624115654741"]
fetched_at: "2026-11-28T12:16:51.932156+00:00"
---

# OpenAI Agent Skills

## 出来ること

- READMEによると、Agent SkillsはAIエージェントが特定タスクを実行するための指示、スクリプト、リソースをまとめたフォルダで、Codex向けのスキルをカタログ化・配布している。

## 目的・背景

- チームや個人が使う能力を、繰り返し利用できる形でパッケージ化する目的が説明されている。READMEはこのリポジトリをdeprecatedとし、現在のCodexスキルおよびプラグインの例としてopenai/pluginsを案内している。

## 依存関係

- READMEには、個別スキルの依存関係の一覧は記載されていない。

## 実行条件

- READMEには、実行環境や必要なランタイムの指定は記載されていない。`.system`内のスキルは最新バージョンのCodexに自動インストールされ、curatedまたはexperimentalのスキルはCodexのskill-installerでインストールすると説明されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- curatedスキルはCodex内で`$skill-installer gh-address-comments`のように名前を指定してインストールする。experimentalスキルはフォルダを指定し、またはGitHub上のスキルディレクトリURLを渡してインストールできる。インストール後はCodexを再起動する。READMEは新しいスキルを追加する場合、現行のBuild pluginsガイドを参照するよう案内している。

## 変更履歴

- 2026-12-04: 初回登録
