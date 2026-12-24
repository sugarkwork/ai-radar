---
name: "Pi Mobile"
genre: "coding-agent"
url: "https://github.com/ayagmar/pi-mobile"
repo: "ayagmar/pi-mobile"
license: "MIT"
stars: 128
language: "Kotlin"
created: "2026-02-14"
updated: "2026-10-03"
forks: 23
open_issues: 4
commits_30d: 0
commit_cadence: "stale"
commits_90d: 2
size_kb: 1237
archived: false
flags: []
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
risk_notes: ""
sources: ["https://x.com/GitTrend0x/status/2135631636108611659"]
fetched_at: "2026-12-24T05:24:10.662257+00:00"
---

# Pi Mobile

## 出来ること

- Androidアプリから、ノートPC上で動作するPi coding agentのセッションを閲覧・再開し、プロンプト送信、停止、steer、follow-up、モデル選択、画像添付、セッションのインポート・エクスポートなどを行える。ブリッジを介してTailscale上で接続する。これらはREADMEに記載された機能で、独立した実機検証はしていない。

## 目的・背景

- Pi coding agentをノートPCで実行したまま、離れた場所からAndroid端末でセッションを操作するためのクライアント。READMEによると、アプリはPiへ直接接続せず、Node.jsブリッジがWebSocketとPiの標準入出力JSONプロトコルを中継する。

## 依存関係

- READMEのセットアップ手順では、ノートPC側にpi-coding-agent（最低・テスト対象バージョンとして0.80.6）、Node.jsブリッジ、pnpm、Tailscaleを用意する。AndroidアプリはAPKをインストールするか、Gradle Wrapperでビルドする。

## 実行条件

- READMEに記載された構成は、PiとブリッジをノートPCで動かし、Androidアプリからブリッジへ接続する方式。ブリッジの既定バインド先は127.0.0.1:8787で、端末から接続する場合はノートPCのTailscale IPをBRIDGE_HOSTに設定する。接続にはBRIDGE_AUTH_TOKENが必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順: ノートPCにpi-coding-agent 0.80.6以上をインストールし、リポジトリのbridgeディレクトリでpnpm installを実行する。bridge/.envにBRIDGE_AUTH_TOKENを設定してpnpm startで起動する。Android側はAPKをインストールするか./gradlew :app:assembleDebugでビルドする。bridgeディレクトリでpnpm pairを実行してQRコードを表示し、アプリのHosts画面からScan QRで読み取って接続を保存する。

## 変更履歴

- 2026-12-24: 初回登録
