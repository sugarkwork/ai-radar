---
name: "grokbot-x"
genre: "coding-agent"
url: "https://github.com/YannisKiefer/grokbot-x"
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 元投稿は146個のGrok Botテンプレートや700以上の稼働ボットを主張していますが、対象READMEはX成長エージェントとして説明し、Quickstartでは5つのSKILL.mdファイルに言及しています。テンプレート数と稼働数はREADMEで確認できません。 元投稿は「146 Grok Bot templates」「700以上がGitHubで稼働」などと述べていますが、対象リポジトリのREADMEはX成長エージェントとして説明し、Quickstartでは5つのSKILL.mdをGrok Botのスキルフォルダに配置するとしています。テンプレート数や稼働数の主張はこのREADMEでは確認できません。README記載の効果や運用上の主張は独立検証していません。"
repo: "YannisKiefer/grokbot-x"
stars: 93
forks: 18
open_issues: 2
size_kb: 1882
language: "Python"
created: "2026-08-26"
updated: "2026-11-09"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 9
commit_cadence: "monthly"
type: "repo"
added: "2026-12-19"
first_seen: "2026-12-19"
sources: ["https://x.com/Bober_smart/status/2121961401363169571"]
fetched_at: "2026-12-19T06:19:11.841978+00:00"
---

# grokbot-x

## 出来ること

- READMEによると、Typefully API経由でオリジナル投稿を公開し、返信はTypefullyの下書きとして作成して人が確認後に公開します。投稿結果をJSONLに記録し、夜間に保留データでスキル編集を評価する構成です。READMEは編集の採否を評価ゲートで決めると説明しています。

## 目的・背景

- READMEでは、X上の投稿候補を調べ、本人の文体で投稿や返信を下書きし、公開後の結果を記録して運用ルールを改善するためのオープンソースツールと説明しています。

## 依存関係

- READMEによると実行時依存はなく、Python標準ライブラリを使用します。投稿にはTypefully APIのAPIキーとSocial Set ID、利用者のハンドルが必要です。

## 実行条件

- Python 3.10以降が必要です。READMEのQuickstartでは、`.env`にTypefully APIキー、Social Set ID、ハンドルを設定し、例示データを配置して状態確認を行った後、投稿スクリプトを実行します。返信は下書きとして作成され、Typefullyの画面で人が公開します。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuickstartに従い、`.env.example`を`.env`にコピーしてTypefullyのAPIキー、Social Set ID、ハンドルを設定します。例示データを所定の場所にコピーし、`python3 skillopt/sleep_cycle.py status`を実行します。オリジナル投稿は`python3 scripts/publish_original.py --text "投稿文"`、返信下書きは`python3 scripts/create_reply_draft.py --text "返信文" --reply-to 返信先URL`で作成します。返信を実際に公開するにはTypefullyの画面で人が操作します。

## 変更履歴

- 2026-12-19: 初回登録
