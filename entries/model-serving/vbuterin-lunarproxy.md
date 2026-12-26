---
name: "lunarproxy"
genre: "model-serving"
url: "https://github.com/vbuterin/lunarproxy"
repo: "vbuterin/lunarproxy"
license: "unknown"
stars: 118
language: "Go"
created: "2026-12-12"
updated: "2026-12-15"
forks: 16
open_issues: 54
commits_30d: 26
commit_cadence: "daily"
commits_90d: 26
size_kb: 509
archived: false
flags: ["unverified"]
risk_notes: "投稿の「無料」「リクエストから身元が分からない」という主張はREADMEで確認できない。READMEはzkAPIを有料推論と説明し、プロンプト書き換えを任意機能としている。プライバシー効果は独立確認されていない。リポジトリのライセンスは取得情報で不明。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/RoundtableSpace/status/2133143849505587596"]
fetched_at: "2026-12-26T02:47:33.067858+00:00"
---

# lunarproxy

## 出来ること

- zkAPI、Tor、ShadeNet向けに設定できるOpenAI互換APIプロキシ。チャット補完、モデル一覧、ストリーミングを中継し、任意のBearer認証、バックエンドプロセスの起動・監視、入金・ステーク用CLIの呼び出しを備える。任意のプロンプト書き換え設定もREADMEに記載されている。

## 目的・背景

- 複数のバックエンドを単一のOpenAI互換APIの入口から利用し、設定や子プロセスの管理をまとめるツールとして説明されている。READMEはzkAPIをprivate paid inferenceと記載している。

## 依存関係

- Go標準ライブラリのみで記述。利用する構成に応じてzkapi-clientd、ShadeNetのCLIまたはプロキシ、Torシステムデーモンなどを別途用意し、実行ファイルや設定ディレクトリを指定する。

## 実行条件

- README記載のビルド手順は `go build -o lunarproxy .`。バックエンドの実行ファイルは設定パスまたはPATHから解決される。必要なバックエンドや設定は選択したtransport・モードによる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリで `go build -o lunarproxy .` を実行し、`lunarproxy config` でtransport、バックエンドの実行ファイルと設定ディレクトリ、必要ならAPIキーを指定する。READMEの例では `lunarproxy deposit all` の後に `lunarproxy start` を実行する。

## 変更履歴

- 2026-12-26: 初回登録
