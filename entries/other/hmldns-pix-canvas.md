---
name: "pix-canvas"
genre: "other"
url: "https://github.com/hmldns/pix-canvas"
repo: "hmldns/pix-canvas"
license: "unknown"
stars: 14
language: "TypeScript"
created: "2025-07-20"
updated: "2026-10-23"
forks: 2
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 1
size_kb: 4278
archived: false
flags: ["unverified"]
risk_notes: "READMEにある「200ms未満で更新」「滑らかな60 FPS描画」などの性能記述は作者側の説明で、独立した実測としては確認していません。READMEにライセンスの記載を確認できず、利用条件は不明です。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/dextune/status/2124827805594833368"]
fetched_at: "2026-12-27T11:30:57.868644+00:00"
---

# pix-canvas

## 出来ること

- 匿名で参加して、5000×5000ピクセルの共有キャンバスに描画できます。ズーム・パン、参加者のカーソル表示、オンライン参加者とのチャットに対応するとREADMEに記載されています。ピクセル更新はWebSocket、カーソルとチャットはWebRTCのデータチャネルを使う構成です。

## 目的・背景

- 共有キャンバスを題材に、リアルタイムWeb技術を使ったアプリを構築し、仕様からAIが複雑なアプリを作れるか試す目的だったとREADMEは説明しています。作者はNautex AIで仕様をまとめ、Claude Codeで実装したと報告しています。これはREADMEにある開発経緯の説明で、独立検証ではありません。

## 依存関係

- README記載の主な構成要素は、フロントエンドがReact、TypeScript、PixiJS、Vite、Tailwind CSS、バックエンドがNode.js、Express、MongoDB、WebSocket（ws）、Mongooseです。Dockerとdocker-compose、Caddy、WebRTC、Sentryも構成要素として挙げられています。

## 実行条件

- READMEはローカル開発とDockerサービスでNode.js 24.22.1 LTSを使うとしています。miseを使う場合は`mise install`、続けて`mise exec -- npm ci`でランタイムと依存関係を用意する手順です。Docker起動は`make up`、開発時は別々の端末で`make dev-frontend`と`make dev-backend`を実行します。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリを取得してディレクトリへ移動し、README記載のNode.js環境と依存関係を用意してから`make up`を実行します。開発モードでは`make dev-frontend`と`make dev-backend`をそれぞれ実行します。READMEではアプリの利用先URLが伏せられているため、起動後のアクセス先はここでは特定できません。

## 変更履歴

- 2026-12-27: 初回登録
