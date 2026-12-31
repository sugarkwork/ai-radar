---
name: "Mediary Scout（巡影）"
genre: "agent-framework"
url: "https://github.com/fancydirty/mediary-scout"
repo: "fancydirty/mediary-scout"
license: "0BSD"
stars: 2176
language: "TypeScript"
created: "2026-06-21"
updated: "2026-12-31"
forks: 179
open_issues: 53
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 26720
archived: false
flags: ["unverified"]
risk_notes: "多端末同期は任意のサービスとして案内されていますが、料金・利用条件の詳細は添付READMEにありません。検索サービスを使った検索・追更の利用条件も、README内のリンク先資料を確認していません。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/bkdgiffug/status/2125884264063361373"]
fetched_at: "2026-12-31T07:13:28.420230+00:00"
---

# Mediary Scout（巡影）

## 出来ること

- READMEによると、115、夸克、UC、光鸭、123、天翼の各网盘を接続し、既存メディアの整理や再生、Cue Agentによる作品検索・転存・追更を行えます。Agentは検索結果や画質・字幕の希望に基づいて候補を選び、ユーザー確認後に転存し、実際の目录を読み戻して確認すると説明されています。安定した検索や定期追更には利用者自身の検索サービス接続が必要です。macOS・Windows向けデスクトップ、Android・Android TV向けクライアント、Docker版が案内されています。これらはREADME記載の機能説明であり、独立した動作確認ではありません。

## 目的・背景

- READMEは、複数の网盘に分散したメディアをまとめ、検索・管理と複数端末での再生をつなぐ目的を説明しています。

## 依存関係

- Docker版はDocker Composeで起動します。README記載のAI機能はOpenAI Chat Completions標準プロトコルを使い、公開Web検索や安定した検索・追更には別途検索サービス等の接続が関係します。

## 実行条件

- Docker版はNAS、ソフトルーター、Linuxサーバー等での利用を案内し、既定のWebポートは3000です。デスクトップ版はmacOS 15以降のApple Silicon、Windows 64-bit x64に対応するとREADMEに記載されています。Android端末版はARM64、Android TV版はARM64またはARMv7と記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Docker版はリポジトリをcloneしてディレクトリへ移動し、`docker compose up -d`を実行します。既定では `http://<主机局域网IP>:3000` を開きます。ポート変更時はREADME記載の `WEB_PORT` を設定します。

## 変更履歴

- 2026-12-31: 初回登録
