---
name: "Grok Bot Templates"
genre: "agent-framework"
url: "https://github.com/cobusgreyling/grok-bot-templates"
repo: "cobusgreyling/grok-bot-templates"
license: "MIT"
stars: 174
language: "JavaScript"
created: "2026-08-29"
updated: "2026-09-24"
forks: 35
open_issues: 7
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 6
size_kb: 768
archived: false
flags: ["unverified"]
risk_notes: "README上の手順・機能説明は独立検証していない。投稿にある「146 templates」「$28,700」「700以上がGitHubで稼働」という主張は、READMEの「49 templates」等と一致する根拠を確認できず、掲載対象に含めない。"
type: "repo"
added: "2026-12-19"
first_seen: "2026-12-19"
sources: ["https://x.com/Bober_smart/status/2121961401363169571"]
fetched_at: "2026-12-19T06:15:28.376447+00:00"
---

# Grok Bot Templates

## 出来ること

- 作者のREADMEによると、Grok Bot向けに49個のテンプレート、10チーム、47スキル、8ルーチンを提供し、プロフィールの雛形やチーム構成を選んで利用できます。Bot Readyスコアやテンプレート検証用CLIも案内されています。

## 目的・背景

- READMEは、Botの役割・境界・スキル・ルーチン・チーム構成を定義する「operating contracts」のカタログとして紹介しています。xAIとは無関係のプロジェクトと明記されています。

## 依存関係

- READMEの貼り付け手順はNodeやリポジトリのcloneを必要としないと説明されています。CLIは任意で、GitHub経由のnpxコマンドが案内されています。

## 実行条件

- READMEの手順ではGrok BotアカウントでBotを作成し、START.mdのURLを送信するか、PROFILE.mdをBot actions → Edit Profileに貼り付けます。必要なプラグインを接続するよう案内されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順: Grok Botで「New → Create new agent」を選び、Setupという名前で作成。`https://raw.githubusercontent.com/cobusgreyling/grok-bot-templates/main/START.md` を貼り付けて送信し、チームを選択します。READMEはEngを例に挙げ、列挙されたプラグインを接続し、最初の週はL1（下書き）に留めるよう案内しています。単一のPROFILEを使う場合はraw PROFILE.mdをBot actions → Edit Profileに貼り付け、ルーチンは2回の実行結果を確認してから有効にするよう記載されています。

## 変更履歴

- 2026-12-19: 初回登録
