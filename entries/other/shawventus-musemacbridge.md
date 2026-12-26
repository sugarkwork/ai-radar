---
name: "MuseMacBridge"
genre: "other"
url: "https://github.com/ShawVentus/MuseMacBridge"
repo: "ShawVentus/MuseMacBridge"
license: "MIT"
stars: 0
language: "Swift"
created: "2026-12-24"
updated: "2026-12-24"
forks: 0
open_issues: 0
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 1
size_kb: 48
archived: false
flags: ["unverified"]
risk_notes: "READMEによると、共用入口モードは文字の往復を一度確認済み。独立モードは微信QRコード取得まで確認済みで、初回スキャンから返信受信までの全工程は未確認。macOS 14以降、Apple Silicon、英語UIのMuseが対象。アプリはApple公証を受けていない。画像・ファイル・グループチャット等は保証されない。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/yttySs/status/2136376196501741776"]
fetched_at: "2026-12-26T04:08:47.340730+00:00"
---

# MuseMacBridge

## 出来ること

- 微信のボットへ送った文字をMac上のMuse Main Chatに送り、Main Chatの新しい文字返信と通知を微信へ転送する。READMEでは、私聊の単行文字を対象としている。

## 目的・背景

- Macでログイン済みのMuseと微信をつなぐ非公式ツール。独立モードは本機上で動作し、プロジェクト運営者の中継サーバーを使わないとREADMEに記載されている。

## 依存関係

- 独立モードではターミナル、Codex、Node.js、Muse SDKキー、Bluetoothペアリングは不要。Mac上のMuseと微信ボット用アカウントが必要。共用入口モードは既存サービス側の条件による。

## 実行条件

- macOS 14以降、Apple Silicon、英語UIのMuseが対象。Macを起動状態に保ち、Museを実行し続ける必要がある。再起動後は同期を手動で再開する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のv0.1.2 Apple Silicon向けDMGを開き、アプリをApplicationsへ移動する。まず「オフライン演示 → 发送示例」でデモを確認する。実接続ではMacでMuseにログインしてMain Chatを開き、「设置真实连接」から案内に従ってアクセシビリティ権限を設定し、微信でQRコードを読み取る。同期範囲を確認して「开启同步」を選び、微信からテスト文を送り返信を確認する。

## 変更履歴

- 2026-12-26: 初回登録
