---
name: "OpenProxy"
genre: "model-serving"
url: "https://github.com/quangdang46/openproxy"
flags: ["unverified"]
risk_notes: "READMEによると、GitHubリリースはまだ公開されておらず、install.shは現時点で利用できません。WindowsとmacOSでの実行は未検証で、Windows用インストーラーもありません。実プロバイダーでの検証はOpenAI互換プロバイダー1件に限られるとREADMEに記載されています。"
repo: "quangdang46/openproxy"
stars: 37
forks: 7
open_issues: 15
size_kb: 24911
language: "Rust"
created: "2026-05-08"
updated: "2026-12-15"
archived: false
license: "MIT"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/beautysheep1/status/2135044624842682838"]
fetched_at: "2026-12-22T02:32:41.338456+00:00"
---

# OpenProxy

## 出来ること

- READMEでは、OpenAI／Anthropic／Gemini互換APIを提供し、チャット、Responses、Messages、モデル一覧、埋め込み、画像、音声、検索、Web取得、Gemini形式のgenerateContentなどを扱うローカルAIゲートウェイとして説明されています。プロバイダー接続、フォールバックとアカウントローテーションを使うコンボ、APIキーと利用量管理のためのWebダッシュボードも備えると記載されています。

## 目的・背景

- 複数のAIプロバイダーを共通APIとダッシュボードの背後にまとめる用途のソフトウェアです。README記載の機能や検証状況はプロジェクト側の説明であり、利用環境での動作や効果を独立に確認したものではありません。

## 依存関係

- ソースからビルドする場合、Rust stable 1.97以上が必要です。ダッシュボードのビルドにはNode 22.23.4以上とpnpm 10、grok TLSクライアントのビルドにはCMake、Perl、C/C++コンパイラーが必要で、WindowsではNASMも必要とREADMEに記載されています。実行時の製品はRustバイナリが静的Astroダッシュボードを配信し、Node.jsランタイムやN-API依存は不要とされています。

## 実行条件

- READMEのDocker手順は、.env.exampleから.envを作成してINITIAL_PASSWORDを設定し、docker compose up -d --buildを実行するものです。ソースビルド手順では、webディレクトリでpnpm install --frozen-lockfileとpnpm buildを行い、ルートでcargo build --release --locked -p openproxy-serverを実行します。その後、DATA_DIRとINITIAL_PASSWORDを設定してバイナリを起動します。READMEではLinuxが実証済みで、WindowsとmacOSの実行は未検証とされています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Dockerを使う場合、リポジトリのREADMEにある手順は `cp .env.example .env` で設定ファイルを作成し、`.env` の `INITIAL_PASSWORD` を設定した後、`docker compose up -d --build` を実行する流れです。READMEのinstall.sh手順は、GitHubリリース未公開のため現在はエラーで停止すると明記されています。

## 変更履歴

- 2026-12-22: 初回登録
