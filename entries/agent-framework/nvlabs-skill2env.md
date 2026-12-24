---
name: "Skill2Env"
genre: "agent-framework"
url: "https://github.com/NVlabs/Skill2Env"
repo: "NVlabs/Skill2Env"
license: "Apache-2.0"
stars: 330
language: "Python"
created: "2026-09-16"
updated: "2026-12-22"
forks: 37
open_issues: 2
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 9
size_kb: 67670
archived: false
flags: ["unverified"]
risk_notes: "投稿が言及する「Game Balance Check」について、添付READMEでは機能や収録を確認できない。Skill2Env自体の機能としては記載しない。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/xulijian1994/status/2135637682143547488"]
fetched_at: "2026-12-24T11:15:08.959730+00:00"
---

# Skill2Env

## 出来ること

- Agent Skillsを、Harbor形式のRL向けターミナルタスクに変換する。READMEにはHarbor Hubで公開されるデータセットとして、7496件のタスクを含むskill2envと、1508件のeasy-to-medium部分集合skill2env-liteが記載されている。

## 目的・背景

- Skill2EnvはAgent SkillsをRL向けタスクとして生成するツール。READMEでは、SkillHub内のライセンスに配慮したSkillフォルダーを入力にできると説明している。

## 依存関係

- Linuxホスト、稼働中のDocker、Python 3.12以上、uvが必要。生成時はインターネット接続が必要で、READMEによるとplannerとcreatorコンテナが公開アセットを調査・ダウンロードする。Codex CLIの認証情報も必要。

## 実行条件

- READMEは4 CPUホストで小規模サンプルから最大2タスクを生成する場合、初回のイメージ構築を含め20〜30分を目安としている。Codex認証には`~/.codex/auth.json`を使い、Docker Hubへのログインも案内されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順は、リポジトリを取得して`uv sync`を実行し、Codex CLIをインストールして`codex login`、Docker Hubへ`docker login`した後、`uv run skill2env generate --input-root SkillHub/test_samples/game-developer --out output/quickstart --max-tasks-per-skill 2 --max-parallel-workers 2`を実行する。

## 変更履歴

- 2026-12-24: 初回登録
