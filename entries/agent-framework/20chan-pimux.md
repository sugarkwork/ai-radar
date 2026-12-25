---
name: "pimux"
genre: "agent-framework"
url: "https://github.com/20chan/pimux"
repo: "20chan/pimux"
stars: 7
forks: 0
open_issues: 0
size_kb: 16710
language: "TypeScript"
created: "2026-12-14"
updated: "2026-12-24"
archived: false
license: "MIT"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/GitTrend0x/status/2133457292523721176"]
fetched_at: "2026-12-25T06:41:42.564054+00:00"
---

# pimux

## 出来ること

- READMEによると、接続したマシンのpiセッションを一覧表示し、会話やツール呼び出しをライブで閲覧できる。Webからの指示、モデル切り替え、通知、チーム共有に対応する。任意のホストデーモンを使うと、端末を開かずにセッションを開始・停止できる。

## 目的・背景

- 複数の端末やマシンに分散したpiを、PCやスマートフォンのブラウザーから管理するためのツール。各マシンの拡張がサーバーへ外向きに接続し、会話と指示を中継する。

## 依存関係

- READMEでは、サーバー側にDocker、エージェントを動かす各マシンにpi 1.4以上とNode.js 22以上を要求している。サーバーは.NETとSQLiteを使用する。

## 実行条件

- TLSを設定したドメインとサーバーが必要。サーバーは127.0.0.1:5400で待ち受けるため、前段にTLS対応プロキシを置く。READMEではCaddyの設定例を示している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. リポジトリを取得し、`.env.example`を`.env`にコピーする。
2. `.env`にAGG_MASTER_KEYと管理者用AUTH_PASSWORDを設定する。鍵の生成例は`openssl rand -base64 32`。
3. `docker compose up -d --build`で起動し、TLSプロキシを設定する。
4. Web画面に管理者でログインする。各マシンのpiで`/pimux login <server url>`を実行し、Web画面に表示される一回限りのコードでペアリングする。

## 変更履歴

- 2026-12-25: 初回登録
