---
name: "hermes-afterthought"
genre: "agent-framework"
url: "https://github.com/MrNutellaKeks/hermes-afterthought"
repo: "MrNutellaKeks/hermes-afterthought"
license: "MIT"
language: "Python"
created: "2026-12-22"
updated: "2026-12-30"
forks: 5
open_issues: 0
commits_30d: 19
commit_cadence: "weekly"
commits_90d: 19
size_kb: 626
archived: false
stars: 60
flags: ["unverified"]
risk_notes: "一次資料で未確認: 実行条件。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/GitTrend0x/status/2138122932907843841"]
fetched_at: "2026-12-31T12:32:31.716566+00:00"
---

# hermes-afterthought

## 出来ること

- Hermes Agentの会話が途切れた後、約束・保留中の決定・レビュー待ちPR・日付などのスレッドを追跡し、期限時にGitHub、ウェブ、以前の会話やメモリを確認して通知要否を判断する。PRのマージや在庫状況などの定期確認、長時間続くcronジョブやPRチェックの失敗調査、任意のGmail・Google Calendar連携、1日1件のアイデア提案にも対応するとREADMEは説明している。通常の実行は読み取り専用で、操作を実行せずチャットで提案する。これらは作者による機能説明であり、独立した動作検証はしていない。

## 目的・背景

- 会話後も未完了事項を追い、情報を再確認して必要なときに先回りして知らせるHermes Agent用プラグイン。READMEでは、通知前に情報源を確認し、古い情報や情報源と食い違うノートを保留する仕組みも説明されている。

## 依存関係

- READMEによると、Hermes 1.0以降と接続済みのメッセージングプラットフォームが必要。Hindsight、Gmail、Google Calendar連携は任意。Hermes以外に追加依存関係はなく、標準ライブラリのみと記載されている。

## 実行条件

- README記載の手順は `hermes plugins install MrNutellaKeks/hermes-afterthought --enable` を実行し、通知先のチャットで `/afterthought setup` を行う。端末からは `hermes afterthought setup telegram:12345` の形式で設定できる。セットアップ前は実行されない。セットアップにより `afterthought-think` と `afterthought-speak` のcronジョブを作成する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Hermes 1.0以降とメッセージングプラットフォームを用意する。
2. `hermes plugins install MrNutellaKeks/hermes-afterthought --enable` を実行する。
3. 通知を受け取るチャットで `/afterthought setup` を実行する。
4. 更新後は同じ通知先を指定してセットアップを再実行する。

## 変更履歴

- 2026-12-31: 初回登録
