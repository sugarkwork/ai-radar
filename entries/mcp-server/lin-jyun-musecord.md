---
name: "MuseCord"
genre: "mcp-server"
url: "https://github.com/Lin-Jyun/MuseCord"
repo: "Lin-Jyun/MuseCord"
license: "MIT"
stars: 0
language: "TypeScript"
created: "2026-12-25"
updated: "2026-12-25"
forks: 0
open_issues: 0
commits_30d: 40
commit_cadence: "daily"
commits_90d: 40
size_kb: 1873
archived: false
flags: ["unverified"]
risk_notes: "READMEに記載された機能・安全性・実測内容は作者側の説明で、独立検証は確認できていません。中継モードの利用にはCloudflare Workerの設定とMuse側への最新プロンプト貼り付けが必要な機能があります。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/yttySs/status/2136376196501741776"]
fetched_at: "2026-12-26T04:08:47.375234+00:00"
---

# MuseCord

## 出来ること

- READMEによると、Windows 10/11 x64向けのDiscord × Muse AIデスクトップアプリです。Discord BotのGUI設定、Muse中継・OpenAI Chat Completions互換API・ローカルOllama接続、AIペルソナ切替、サーバー許可リスト、記憶管理、画像・ファイルの入出力、YouTube音楽再生などを案内しています。中継モードではPCから外部への受信ポートを開けずにCloudflare Worker経由で接続すると説明されています。

## 目的・背景

- Muse AIをDiscordから利用するためのWindowsデスクトップ制御画面と、Discord Bot・中継Workerを組み合わせるプロジェクトです。READMEは、認証情報をWindows Credential Managerに保存すること、公開チャンネル向けの制御やローカル送信内容の検査、記憶書き込みポリシーを備えると説明しています。これらはREADME上の説明であり、独立確認された効果ではありません。

## 依存関係

- READMEに記載された構成要素はTauri v2、React、TypeScript、Rust、Cloudflare Worker、SQLite Durable Objectです。音楽エンジンには@discordjs/voice、DAVE E2EE、Opus、yt-dlp、ffmpeg、denoを挙げています。

## 実行条件

- README記載の配布対象はWindows 10/11 x64で、GitHub Releasesに`MuseCord_*_x64-setup.exe`を案内しています。中継モードではCloudflare WorkerのデプロイとDAEMON_TOKEN・MUSE_TOKENの設定が必要です。READMEのQuick Startは`cd relay`、`npm install`、`npx wrangler login`、`npx wrangler deploy`、各トークンのsecret登録を示しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 配布版を使う場合はREADME記載のGitHub ReleasesからWindows x64インストーラーを取得します。中継モードを自分で用意する場合はリポジトリの`relay`ディレクトリで依存関係を導入し、Wranglerでログイン・デプロイ後、`DAEMON_TOKEN`と`MUSE_TOKEN`をWorker secretsに登録します。READMEでは機能によってWorkerの再デプロイとMuseへの最新プロンプト貼り直しを要件にしています。

## 変更履歴

- 2026-12-26: 初回登録
