---
name: "fanzha-ai-proxy"
genre: "model-serving"
url: "https://github.com/lfzk550/fanzha-ai-proxy"
flags: ["malicious", "unverified"]
risk_notes: "READMEはADB経由のアプリ私有データベース読み出し、WebViewのNetworkタブや通信傍受によるAuthorizationトークン取得を案内している。認証情報の不正取得・利用につながり得る。 確認結果（公式READMEとの相違）: 対象リポジトリは lfzk550/fanzha-ai-proxy と特定済みだが、READMEのclone手順は Mai-xiyu/fanzha-ai-proxy を指定している。両リポジトリが同一内容・同一版かは確認できない。 READMEのclone手順は別のリポジトリ Mai-xiyu/fanzha-ai-proxy を指定しており、対象リポジトリ lfzk550/fanzha-ai-proxy との関係や手順の対象版は確認できない。README記載のトークン取得方法はアプリの認証情報を抽出・複製する手順を含む。許可された自分の環境でのみ扱うこと。 GitHub APIでライセンスを確認できていません。"
repo: "lfzk550/fanzha-ai-proxy"
stars: 1281
forks: 497
open_issues: 0
size_kb: 0
language: "unknown"
created: "2026-09-07"
updated: "2026-09-07"
archived: false
license: "unknown"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/awe0_io/status/2134188160771088612"]
fetched_at: "2026-12-22T10:59:26.582728+00:00"
---

# fanzha-ai-proxy

## 出来ること

- READMEは、国家反诈AIをOpenAI互換の `/v1/chat/completions` と `/v1/models` を提供するプロキシとして説明し、SSEストリーミング、非ストリーミング応答、Authorizationヘッダーまたは環境変数による認証設定、Access TokenとRefresh Tokenの更新機能を挙げている。NextChat、OneAPI / New API、LobeChat、Codex CLIなどとの接続例も掲載されている。これらはREADME上の説明であり、独立した動作確認ではない。

## 目的・背景

- READMEによると、国家反诈AIのバックエンド認証にJWTを使う前提で、Access Tokenを使って接続し、Refresh Tokenを設定するとトークンの自動更新を行う設計。READMEは最長約90日再ログイン不要と説明しているが、条件や実際の継続期間は確認されていない。

## 依存関係

- README記載の導入手順はPython 3.9以上を環境条件として示し、`requirements.txt` から依存パッケージをインストールする。依存パッケージの内訳は添付READMEに記載がない。

## 実行条件

- READMEの手順では、リポジトリをcloneして `pip install -r requirements.txt` を実行し、`.env.example` を `.env` にコピーする。`FANZHA_ACCESS_TOKEN` を設定し、任意で `FANZHA_REFRESH_TOKEN` を設定して `python main.py` で起動する。Windows PowerShellとLinux/macOSの環境変数設定例、およびOpenAI SDKとcURLによる呼び出し例がある。サービスの既定URLは提供されたREADME内で伏せられている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順に従う場合、Python 3.9以上の環境でclone先を確認し、依存関係をインストールしてトークン環境変数を設定後、`python main.py` を実行する。続けてOpenAI互換クライアントの接続先とAPIキーを設定する。なお、READMEのclone URLは対象として特定済みのリポジトリと異なるため、対象リポジトリの手順としてそのまま実行できるかは未確認。

## 変更履歴

- 2026-12-22: 初回登録
