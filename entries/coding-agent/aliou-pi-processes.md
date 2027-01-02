---
name: "pi-processes"
genre: "coding-agent"
url: "https://github.com/aliou/pi-processes"
repo: "aliou/pi-processes"
license: "unknown"
stars: 114
language: "TypeScript"
created: "2026-02-18"
updated: "2027-01-01"
forks: 35
open_issues: 10
commits_30d: 12
commit_cadence: "weekly"
commits_90d: 73
size_kb: 1338
archived: false
flags: ["unverified"]
risk_notes: "READMEではWindowsは未対応と明記。ライセンスは確認できず、利用条件は不明。READMEに記載された機能・手順の実機での再現性は未確認。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/GitTrend0x/status/2138893061803364619"]
fetched_at: "2027-01-02T07:37:17.424203+00:00"
---

# pi-processes

## 出来ること

- Piで長時間コマンドをバックグラウンド実行し、実行中も会話を続けられる。READMEでは開発サーバー、テストウォッチャー、ローカルAPI、ビルド出力の監視を例示。`/ps`でプロセス一覧と出力を確認し、ログ表示、ドックへの固定、停止、完了済み項目の削除ができる。プロセスの準備完了ログ、エラー、終了を契機にPiへ通知する仕組みも説明されている。

## 目的・背景

- 長時間動くコマンドの完了を待たず、Piが別の作業を続けられるようにする拡張。README記載の機能説明であり、独立した実機評価ではない。

## 依存関係

- READMEに具体的な依存パッケージの記載なし。Pi拡張としてインストールする手順が示されている。

## 実行条件

- READMEの対応OSはmacOSとLinux。Windowsは未対応と記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Piで `pi install npm:@aliou/pi-processes` または `pi install git:github.com/aliou/pi-processes` を実行して導入する。`/ps`でプロセスパネルを開き、`/ps:logs [id]`でログを確認、`/ps:pin [id]`で固定、`/ps:kill [id]`で停止、`/ps:clear`で完了済み項目を整理する。

## 変更履歴

- 2027-01-02: 初回登録
