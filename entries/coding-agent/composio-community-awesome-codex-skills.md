---
name: "Awesome Codex Skills"
genre: "coding-agent"
url: "https://github.com/composio-community/awesome-codex-skills"
repo: "composio-community/awesome-codex-skills"
license: "unknown"
stars: 17658
language: "Python"
created: "2026-01-12"
updated: "2026-07-26"
forks: 1892
open_issues: 456
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 4390
archived: false
flags: ["unverified"]
risk_notes: "確認時点で直近30日・90日のコミットはいずれも0件で、更新状況は停滞。READMEのQuickstartは ComposioHQ/awesome-codex-skills をclone・指定する一方、対象URLは composio-community/awesome-codex-skills。両者の関係は添付READMEだけでは確認できないため、インストール時の参照先に注意。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/ruyi3699/status/2133846730894401967"]
fetched_at: "2026-12-24T07:33:20.975696+00:00"
---

# Awesome Codex Skills

## 出来ること

- Codex CLIとAPIのワークフロー自動化に使えるスキルを集めたリスト。開発、コラボレーション、文章作成、データ分析、ユーティリティなどのカテゴリがあり、各項目に概要や配布先、README内のものにはインストール例が記載されている。

## 目的・背景

- 実用的なCodexスキルを集め、タスクに合わせて利用できるようにすることを目的としている。

## 依存関係

- Skill Installerを使う手順ではPythonスクリプトを実行する。手動導入ではスキルフォルダをCodexのskillsディレクトリへコピーする。各スキル固有の依存関係はREADMEの一覧だけでは確認できない。

## 実行条件

- README記載の手順では、導入先にCODEX_HOME/skillsを使い、既定値は~/.codex/skills。導入後にCodexを再起動する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Skill Installerを使う場合、READMEはリポジトリをcloneし、対象スキルのパスを指定して `python skill-installer/scripts/install-skill-from-github.py --repo ComposioHQ/awesome-codex-skills --path meeting-notes-and-actions` を実行する手順を示している。手動の場合は希望するスキルフォルダをCODEX_HOME/skillsへコピーしてCodexを再起動する。

## 変更履歴

- 2026-12-24: 初回登録
