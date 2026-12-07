---
name: "MHub"
genre: "link-service"
url: "https://github.com/jizizr/mhub"
repo: "jizizr/mhub"
license: "AGPL-3.0"
stars: 230
language: "Rust"
created: "2026-10-22"
updated: "2026-11-28"
forks: 43
open_issues: 0
commits_30d: 41
commit_cadence: "daily"
commits_90d: 82
size_kb: 5231
archived: false
flags: ["unverified"]
risk_notes: "利用可能な機能は各プラットフォームのアカウント、地域、上流APIに依存する。Apple Music再生には利用者自身によるアカウントとwrapperサービスの設定が必要。音楽API自体にユーザー認証はなく、共有アカウントを設定したサービスを匿名で公開しないようREADMEが注意している。"
type: "repo"
added: "2026-12-07"
first_seen: "2026-12-07"
sources: ["https://x.com/fhwofjow51260/status/2120854131195957612"]
fetched_at: "2026-12-07T07:40:52.098483+00:00"
---

# MHub

## 出来ること

- Apple Music、网易云音乐、QQ音乐など複数サービスの検索、プレイリスト取り込み、曲の照合をまとめたセルフホスト型プレーヤー。READMEには、ALACのブラウザ内WASM再生、逐字歌詞、オフライン用キャッシュ、PWA、任意のアカウント同期などが記載されている。利用できる機能は各サービスのアカウント、地域、上流APIに依存する。

## 目的・背景

- 複数の音楽サービスの検索やプレイリストを一つのキューに集約し、ブラウザで再生することを目的とする。READMEはApple Musicウェブ版に沿った画面構成と操作を説明している。

## 依存関係

- Dockerでの起動にはDocker EngineとDocker Compose v2が必要。ローカル開発ではRust 1.96以降、Node.js 22.12以降、FFmpeg/FFprobeが必要とREADMEに記載されている。

## 実行条件

- README記載のDocker手順は、設定ファイルと環境ファイルをコピーしてから `docker compose up -d --build` を実行する。初回ビルドではRust、ALAC WASM、フロントエンドをビルドする。外部公開にはアクセス制御付きHTTPSリバースプロキシを使うようREADMEが案内している。音楽API自体にはユーザー認証がない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEのDocker手順：`git clone https://github.com/jizizr/mhub.git`、`cd mhub`、`cp config.example.toml config.toml`、`cp .env.example .env`、必要に応じて `config.toml` を編集し、`docker compose up -d --build` を実行する。接続先URLは提供資料で非公開化されているためここでは示さない。

## 変更履歴

- 2026-12-07: 初回登録
