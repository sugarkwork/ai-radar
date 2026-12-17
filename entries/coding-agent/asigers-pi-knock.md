---
name: "pi-knock"
genre: "coding-agent"
url: "https://github.com/Asigers/pi-knock"
repo: "Asigers/pi-knock"
license: "MIT"
stars: 120
language: "TypeScript"
created: "2026-10-03"
updated: "2026-12-14"
forks: 10
open_issues: 5
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 61
size_kb: 2212
archived: false
flags: ["unverified"]
risk_notes: "Pi 0.87+、Node.js 22.19+が必要。セットアップ時に資格情報を入力するが、Piの標準入力はマスクされないため、READMEはプライベートな端末またはセッションでの入力を案内している。通知先サービス側の利用条件はこのREADMEでは確認していない。"
type: "repo"
added: "2026-12-17"
first_seen: "2026-12-17"
sources: ["https://x.com/GitTrend0x/status/2121860813757555177"]
fetched_at: "2026-12-17T23:28:36.876529+00:00"
---

# pi-knock

## 出来ること

- Piのタスク完了、失敗、入力・確認待ちをPushover、ntfy、Webhook経由で通知する拡張。READMEによると、完了通知は自動リトライとキュー処理が落ち着いた後に送られる。通知配信には一時的な失敗への再試行があり、ロック画面には既定でプロンプト本文を含めない。

## 目的・背景

- デスクトップ通知だけでは席を離れたときにPiの状況が分かりにくいため、スマートフォンや時計などへ重要な状況を通知する。これはREADMEに記載されたプロジェクトの目的。

## 依存関係

- Pi coding agent 0.87以上、Node.js 22.19以上。通知にはPushover、ntfy、またはWebhookの設定が必要。

## 実行条件

- Pi内で拡張を使う。npmで導入する場合は `pi install npm:@asigers/pi-knock` を実行し、Piを再起動するか `/reload` した後、`/knock setup` で通知先と設定を登録する。設定保存時にテスト通知が送られる。`/knock test` で再度配信を確認でき、失敗診断には `/knock doctor` を使う。npm版とGit版を同時に導入すると二重読み込みと重複通知の可能性があるため、導入元は一つにする。資格情報入力時は標準入力がマスクされないため、プライベートな端末またはセッションを使う。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Pi 0.87以上とNode.js 22.19以上を用意する。
2. `pi install npm:@asigers/pi-knock` を実行する。
3. Piを再起動するか `/reload` を実行し、`/knock setup` でPushover、ntfy、Webhookのいずれかを設定する。
4. `/knock test` で通知を確認する。届かない場合は `/knock doctor` を実行する。

## 変更履歴

- 2026-12-17: 初回登録
