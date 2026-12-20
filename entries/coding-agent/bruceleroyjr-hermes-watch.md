---
name: "Hermes Watch"
genre: "coding-agent"
url: "https://github.com/bruceleroyjr/hermes-watch"
repo: "bruceleroyjr/hermes-watch"
license: "MIT"
stars: 32
language: "JavaScript"
created: "2026-10-23"
updated: "2026-10-25"
forks: 5
open_issues: 1
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 14
size_kb: 261
archived: false
flags: ["unverified"]
risk_notes: "投稿は承認後にアプリを閉じても結果がTelegramに送られると説明しているが、READMEはビルド結果のTelegram通知設定には触れる一方、承認後の動作を同じ形では説明していない。投稿のこの詳細はREADMEでは確認できない。"
type: "repo"
added: "2026-12-20"
first_seen: "2026-12-20"
sources: ["https://x.com/GitTrend0x/status/2122177873049997543"]
fetched_at: "2026-12-20T19:15:31.047831+00:00"
---

# Hermes Watch

## 出来ること

- READMEの説明では、Amazfit Active 2などのZepp OSウォッチから音声を録音し、PC側のWhisperで文字起こししてHermes Agentに質問する。回答は腕時計にテキストで表示され、音声読み上げを有効にすると音声でも再生される。Hermesの実行中に承認要求が発生した場合は、腕時計にApprove、Deny、Replyのカードを表示する。これらはREADMEに記載された作者の説明で、独立した動作確認結果ではない。

## 目的・背景

- PC上のHermes Agentを腕時計から利用し、質問への回答確認やコード変更などの承認を手元で行うことを目的とする。READMEでは、時計アプリ、スマートフォン上のZeppアプリ、Tailscale経由のPCリレー、Whisper用ワーカー、Hermes Agent APIサーバーで構成すると説明している。

## 依存関係

- README記載の要件は、Amazfit Active 2または類似のZepp OS 4ウォッチ、スマートフォンのZeppアプリ、Hermes AgentとAPIサーバーを動かすWindows PC、Node.js 20以上、Python 3.10以上、PCとスマートフォンのTailscale、Zeus CLI、Zepp開発者アカウント。音声読み上げにはedge-ttsを使い、READMEは回答文がMicrosoftへ送られるクラウドサービスと説明している。テキスト送信やTesla連携、Gmail・Claude Code連携には任意のMCP設定が記載されている。

## 実行条件

- README記載では、PC上でHermes Agent APIサーバーを起動し、リレーとWhisper用ワーカーを実行する。時計アプリはZepp開発者コンソールで登録し、アプリIDを設定してビルドする。対象時計はAmazfit Active 2（Zepp OS）で、作者は他の円形Zepp OS 4時計も小規模な変更で利用できるとしている。後者を含め、実機互換性は独立確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順：1) `config.example.json`を`config.json`へコピーして設定し、共有トークンを設定する。2) `python -m venv stt\\.venv`を実行し、`stt\\.venv\\Scripts\\pip install -r stt\\requirements.txt`で依存関係を入れて、`stt\\.venv\\Scripts\\python stt\\stt_worker.py`で音声認識ワーカーを起動する。3) Hermesの`API_SERVER_KEY`を`%LOCALAPPDATA%\\hermes\\.env`に設定して`node relay.js`を起動し、Tailscale Serveを設定する。4) Zepp開発者コンソールでアプリを登録し、`zepp-app/app.json`にIDを設定する。`cd zepp-app`、`npm ci`、`node build.mjs`の後、`zeus preview -t "Amazfit Active 2 (Round)"`でプレビューし、ZeppアプリでQRコードを読み取る。手順とコマンドはREADMEに記載されたもので、実行検証はしていない。

## 変更履歴

- 2026-12-20: 初回登録
