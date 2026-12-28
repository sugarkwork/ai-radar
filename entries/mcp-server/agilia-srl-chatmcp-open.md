---
name: "chatmcp-open"
genre: "mcp-server"
url: "https://github.com/Agilia-srl/chatmcp-open"
repo: "Agilia-srl/chatmcp-open"
license: "AGPL-3.0"
stars: 0
language: "TypeScript"
created: "2026-12-28"
updated: "2026-12-28"
forks: 0
open_issues: 0
commits_30d: 9
commit_cadence: "weekly"
commits_90d: 9
size_kb: 75
archived: false
flags: ["unverified"]
risk_notes: "READMEの主張に基づく登録で、独立した動作検証は未実施。ChatGPTとの接続はREADMEで未試験とされている。Meta料金に関する記載はREADME記載の情報であり、Meta公式料金資料との照合は未実施。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/KOF97AI/status/2137530014841409754"]
fetched_at: "2026-12-28T15:14:08.416080+00:00"
---

# chatmcp-open

## 出来ること

- Meta公式WhatsApp Business PlatformのCloud APIを通じて、MCP対応エージェントからWhatsApp Businessの会話を扱うサーバーです。READMEには、番号・会話一覧、会話の読み込み、メッセージ検索、メディア取得、送信状況確認、既読化、テンプレートの一覧・取得・作成・削除が記載されています。自由形式の返信は相手からの直近メッセージから24時間以内、時間外や先に送る場合は承認済みテンプレートを使う仕様です。グループと通話には対応せず、WhatsAppユーザー名で電話番号を隠す相手からのメッセージは現状スキップされるとREADMEにあります。

## 目的・背景

- 非公式クライアント方式を使わず、Meta公式Cloud APIを自分の環境で提供するMCPサーバーです。READMEによると、1オーナー向けの単一プロセス・単一Postgres構成で、アカウント作成やトラッキングはありません。会話データは自分のPostgres、ファイルはDockerボリュームに保存されます。

## 依存関係

- README記載の構成はDocker Compose、Postgres、Caddyです。CaddyはHTTPS証明書を取得します。既存のリバースプロキシを使う場合は、ComposeのCaddyプロファイルを無効にして、プロキシを127.0.0.1:3000へ向ける手順が示されています。開発時はNode 22.18以降でTypeScriptソースを直接実行でき、ビルド工程は不要とされています。

## 実行条件

- Linuxサーバー、Docker、サーバーを指すドメインが必要で、Metaがメッセージを届けるには公開HTTPSアドレスが必要です。WhatsApp通常アプリまたはWhatsApp Businessアプリで有効化されていない専用電話番号を用意し、Metaアプリ、番号、システムユーザートークンを設定します。自分の番号ではApp Reviewは不要とREADMEに記載されています。Webhook登録後にMetaアプリを公開するまで、実際の相手からのメッセージが届かないことがあります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Dockerを使えるLinuxサーバーと、そのサーバーを指すドメインを用意する。2. Meta側でアプリを作成し、専用番号とシステムユーザートークンを設定する。3. リポジトリを取得し、`.env.example`を`.env`へコピーして値を設定する。4. `docker compose build`を実行し、`docker compose run --rm --no-deps app node src/register.ts`で番号をCloud APIへ一度登録する。5. `docker compose up -d --wait`で起動する。6. MetaのWebhookフォームに公開URLとverify tokenを設定し、`messages`と`account_update`を購読する。7. Metaアプリを公開する。エージェント接続にはStreamable HTTPと`MCP_TOKEN`を使う手順がREADMEにあります。トークンを持つ人は全会話を読み、顧客へ送信できるため、READMEは機密情報として扱うよう説明しています。

## 変更履歴

- 2026-12-28: 初回登録
