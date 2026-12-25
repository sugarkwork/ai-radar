---
name: "Pi Intercom"
genre: "coding-agent"
url: "https://github.com/nicobailon/pi-intercom"
repo: "nicobailon/pi-intercom"
license: "MIT"
stars: 646
language: "TypeScript"
created: "2026-03-12"
updated: "2026-12-21"
forks: 127
open_issues: 5
commits_30d: 18
commit_cadence: "weekly"
commits_90d: 94
size_kb: 1339
archived: false
flags: ["unverified"]
risk_notes: "提示されたREADME本文が途中で切れているため、後半の詳細機能・設定項目は確認できていない。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/GitTrend0x/status/2136356293103251546"]
fetched_at: "2026-12-25T18:45:22.109132+00:00"
---

# Pi Intercom

## 出来ること

- 同一マシンで動作するPiセッション同士が、相手を選んで1対1のメッセージを送受信できる。セッション一覧と状態の確認、エージェントからの送信、添付情報の送信に対応するとREADMEに記載。Alt+Mまたは`/intercom`でセッション選択画面を開ける。

## 目的・背景

- 調査・実行・レビューなど複数のPiセッション間で、コンテキストや調査結果を共有し、必要に応じて協力するための拡張。READMEでは、共有チャットルーム型のpi-messengerと異なり、宛先を選ぶ1対1通信として説明されている。

## 依存関係

- Pi拡張として動作し、接続中のセッション間のメッセージ配送にローカルIPCブローカーを使用する。

## 実行条件

- 各セッションに拡張がインストール・ロードされ、設定で有効であり、インストール後にセッションを起動または再読み込みしていること。ローカルブローカーが起動中、または自動起動できること。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `pi install npm:pi-intercom`でインストールし、Piを再起動する。セッション一覧から相手を選んで送る場合はAlt+Mまたは`/intercom`を使う。エージェントからは`intercom({ action: "send", to: "相手の名前", message: "メッセージ" })`を呼び出す。

## 変更履歴

- 2026-12-25: 初回登録
