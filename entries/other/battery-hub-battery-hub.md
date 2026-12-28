---
name: "Battery Hub"
genre: "other"
url: "https://github.com/battery-hub/battery-hub"
repo: "battery-hub/battery-hub"
license: "MIT"
stars: 466
language: "JavaScript"
created: "2026-07-04"
updated: "2026-12-24"
forks: 34
open_issues: 217
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 12408
archived: false
flags: ["unverified"]
risk_notes: "公式READMEはWindows 10/11対応と記載していますが、個別デバイスの対応範囲は機種・接続方法に依存します。README内でも一部機種は未確認とされています。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/bkdgiffug/status/2137309800023327123"]
fetched_at: "2026-12-28T15:33:54.391114+00:00"
---

# Battery Hub

## 出来ること

- 公式READMEによると、対応するマウス、キーボード、ヘッドセット、コントローラーの電池残量をまとめて表示し、デバイスごとのトレイアイコン、24時間・7日間の履歴、消耗率と残り時間の推定、設定可能な低電量通知を提供します。未認識デバイス向けに30秒スキャンで電池レベルを設定する手順もあります。これらはREADMEに記載された機能説明で、ここでは独立した実機検証をしていません。

## 目的・背景

- 無線デバイスの電池状態を1つのWindowsアプリで確認するためのツールです。READMEは、受信機・ケーブル・Bluetooth経由で残量を読み取り、PC上で動作すると説明しています。

## 依存関係

- READMEに記載なし。

## 実行条件

- 公式READMEの記載ではWindows 10/11向け。インストーラーは現ユーザー向けに導入され、管理者権限は不要です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式README記載の手順: `winget install DORON177.BatteryHub` を実行するか、GitHubのLatest releaseからインストーラーを入手して実行します。起動後、Add deviceから認識済みデバイスはAdd、未認識デバイスはSet upを選択し、30秒スキャン中にデバイスの電源を切って入れ直して、実際の残量に合う値を選びます。

## 変更履歴

- 2026-12-28: 初回登録
