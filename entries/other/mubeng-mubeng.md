---
name: "mubeng"
genre: "other"
url: "https://github.com/mubeng/mubeng"
repo: "mubeng/mubeng"
license: "Apache-2.0"
stars: 2809
language: "Go"
created: "2021-01-16"
updated: "2026-09-10"
forks: 281
open_issues: 30
commits_30d: 0
commit_cadence: "stale"
commits_90d: 1
size_kb: 1829
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・依存関係。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/ruyi3699/status/2119673338993733905"]
fetched_at: "2026-11-23T09:12:58.505700+00:00"
---

# mubeng

> 出典の確認日時: 2026-11-23 09:12 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- プロキシ一覧の利用可能性を確認し、プロキシサーバーとしてリクエストを中継できます。HTTP/Sの各メソッドに対応し、HTTP、SOCKS v4(A)、SOCKS v5、Amazon API Gateway形式のプロキシを扱うとREADMEは説明しています。指定リクエスト数ごとのIP切り替え、失敗時の切り替えと再試行、エラー時のプールからの削除などを設定できます。

## 目的・背景

- READMEでは、プロキシプールの確認を単独のプロキシチェックツールなしで行えること、IPに基づくブルートフォース防止、APIレート制限、WAFブロックなどへの対処にプロキシローテーションを使えることを用途として挙げています。これらの回避効果は環境や利用するプロキシに依存し、独立した実測は確認していません。

## 依存関係

- READMEに記載された導入方法は、リリースのバイナリ、Dockerイメージ、またはGoコンパイラを使ったインストール・ビルドです。

## 実行条件

- 利用時はチェックまたはローテーションに使うプロキシ一覧ファイルが必要です。基本形は `mubeng [-c|-a :8080] -f file.txt [options...]`。サーバーは既定で非同期動作し、先行リクエストの完了を待つには `-s/--sync` を使うようREADMEに記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Goを使う場合は `go install -v github.com/mubeng/mubeng@latest` で導入し、プロキシ一覧を用意して `mubeng -c -f file.txt` でチェックできます。プロキシサーバーを起動する基本形は `mubeng -a :8080 -f file.txt` です。

## 変更履歴

- 2026-12-05: 初回登録
