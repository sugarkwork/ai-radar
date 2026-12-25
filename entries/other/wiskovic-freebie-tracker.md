---
name: "freebie-tracker"
genre: "other"
url: "https://github.com/wiskovic/freebie-tracker"
flags: ["unverified"]
risk_notes: "READMEの本番稼働・コスト削減に関する記述は作者の報告。取得成功率や取りこぼし、実際の費用は独立確認していない。国別の利用資格や無料枠の現行条件は提供元で確認が必要。"
repo: "wiskovic/freebie-tracker"
stars: 1
forks: 2
open_issues: 0
size_kb: 442
language: "Python"
created: "2026-11-11"
updated: "2026-11-14"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 30
commit_cadence: "monthly"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/KAIBLUEXK/status/2133775386077221236"]
fetched_at: "2026-12-25T03:29:32.993018+00:00"
---

# freebie-tracker

## 出来ること

- 登録済み情報源を取得し、前回の取得結果との差分を state/last-diff.json に保存する。AI・GPU・クラウド・開発ツール等の情報を分類し、通知対象の変更がある場合にエージェントが提供元の条件を確認する構成。

## 目的・背景

- 無料枠や補助制度の情報が各国の一覧、フォーラム、公式プログラムページに分散しているため、定期取得と判断処理を分離する。READMEでは一般的な情報源の変更は保存のみとし、選別された情報源の変更でエージェントを起動すると説明している。

## 依存関係

- 取得処理はPython標準ライブラリのみとREADMEに記載。エージェントによる確認・報告は接続先のモデルや実行環境に依存し、トークンを消費する。

## 実行条件

- Python 3でtracker.pyを実行する。定期実行にはcron、systemd timer等を利用できるとREADMEに記載。取得処理にAPIキーやLLM呼び出しは不要と作者は説明している。対応OSと最低Pythonバージョンは添付READMEでは不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリをcloneし、freebie-trackerディレクトリで `python3 tracker.py --seed` を実行して基準データを保存する。次に `python3 tracker.py` を実行し、`state/last-diff.json` を確認する。エージェント側では state/last-run.json の wake_new_count と wake_changed_count の合計が正の場合に確認処理を起動する。

## 変更履歴

- 2026-12-25: 初回登録
