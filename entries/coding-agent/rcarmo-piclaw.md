---
name: "PiClaw"
genre: "coding-agent"
url: "https://github.com/rcarmo/piclaw"
repo: "rcarmo/piclaw"
license: "MIT"
stars: 940
language: "TypeScript"
created: "2026-02-17"
updated: "2026-12-22"
forks: 86
open_issues: 29
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 327149
archived: false
flags: ["unverified"]
risk_notes: "unverified。README記載の手順および機能は実機での動作・再現性を独立確認していない。新規インスタンスにはWebログイン制御がなく、他の端末からアクセスさせる前にブラウザー認証とHTTPSを設定する必要がある。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/GitTrend0x/status/2122585580005441725"]
fetched_at: "2026-12-22T16:16:36.057552+00:00"
---

# PiClaw

## 出来ること

- READMEによると、Pi Coding Agentを基盤に、ブラウザーでエージェントとのストリーミング対話、モデル選択、ファイル閲覧・編集、シェルツールやターミナルの利用、結果の確認ができる。会話、ファイル、スケジュールタスクは訪問間で保持される。モデル要求は設定したプロバイダーへ送られ、ローカルのOpenAI互換サーバーも利用先として記載されている。

## 目的・背景

- PiClawはセルフホスト型のAIワークスペースで、デフォルトは単一ユーザー向け。エージェントとの作業、ファイル編集、コマンド実行、結果確認を同じブラウザー画面にまとめる。READMEは、エージェントが使えるファイルやサービスを制限するため、コンテナー、VMまたは専用マシンでの運用を勧めている。

## 依存関係

- Docker手順ではDockerと、モデルプロバイダーの認証情報または到達可能なローカルモデルサーバーが必要。プロバイダー設定は起動後に行い、Piのプロバイダー認証情報を再利用する。

## 実行条件

- READMEはDockerを推奨方法として記載し、AOTリリースはLinux、Apple Silicon搭載macOS、Windows Server向けとしている。Dockerの初期起動ではポート8080をlocalhostにのみ公開し、`./home`を`/config`、`./workspace`を`/workspace`へマウントする。新規インスタンスにはWebログイン制御がないため、外部アクセスを許す前にブラウザー認証とHTTPSを設定する。エージェントはプロセスユーザーの権限で動作するため、公開するファイルやネットワークを制限する。

対応言語: Web UIは英語、簡体字中国語、日本語に対応。（出典: https://github.com/rcarmo/piclaw）
日本語対応: Web UIの表示言語として日本語に対応。エージェントが扱う文章の言語対応範囲はこの記載からは確認できない。（出典: https://github.com/rcarmo/piclaw）

## 最短手順

- READMEのDocker手順: `mkdir -p ./home ./workspace` を実行し、`docker run -d --init --name piclaw --restart unless-stopped -p 127.0.0.1:8080:8080 -e PICLAW_WEB_PORT=8080 -v "$(pwd)/home:/config" -v "$(pwd)/workspace:/workspace" ghcr.io/rcarmo/piclaw:latest` で起動する。ブラウザーでDockerホストの8080番ポートを開き、チャットで`/login`を送ってモデルプロバイダーを設定し、`/model`でモデルを選ぶ。別端末から利用する前にブラウザー認証とHTTPSを設定する。反復可能なデプロイには`latest`ではなくリリースタグを固定するようREADMEが案内している。

## 変更履歴

- 2026-12-22: 初回登録
