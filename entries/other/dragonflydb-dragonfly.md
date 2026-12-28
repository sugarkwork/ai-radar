---
name: "Dragonfly"
genre: "other"
url: "https://github.com/dragonflydb/dragonfly"
repo: "dragonflydb/dragonfly"
license: "unknown"
stars: 32109
language: "C++"
created: "2021-12-11"
updated: "2026-12-28"
forks: 1321
open_issues: 161
commits_30d: 93
commit_cadence: "daily"
commits_90d: 100
size_kb: 35851
archived: false
flags: ["unverified"]
risk_notes: "READMEの互換性・性能に関する記述はプロジェクト側の説明で、独立した検証結果ではありません。README抜粋ではライセンス条件を確認できず、ライセンスは不明です。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/AKhomssi/status/2137353086054126008"]
fetched_at: "2026-12-28T13:26:03.533479+00:00"
---

# Dragonfly

## 出来ること

- RedisおよびMemcached APIと互換性のあるインメモリデータストアとして、アプリケーションのキャッシュやデータストア用途に利用できるとREADMEは説明しています。Redisの`port`、`bind`、`requirepass`、`maxmemory`などの設定引数にも対応すると記載されています。

## 目的・背景

- モダンなアプリケーション向けのインメモリデータストアとして、既存のRedisやMemcached APIを利用するアプリケーションへの導入を想定しています。READMEは性能・メモリ効率の比較結果も掲載していますが、数値はプロジェクト側が記載したベンチマーク結果です。

## 依存関係

- README抜粋では、利用時の依存関係を確認できません。

## 実行条件

- READMEにはDocker版とCLI版に関する設定の記述があります。具体的な対応OS、必要なハードウェア、導入手順の全条件は、このREADME抜粋からは確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: README自体に日本語版READMEへのリンクがある。これはドキュメントの日本語版の存在を示すもので、製品機能の自然言語対応を意味しない。（出典: https://github.com/dragonflydb/dragonfly）

## 最短手順

- READMEの例では、`dragonfly --requirepass=foo --bind localhost`でパスワード認証とlocalhostへのbindを指定して起動します。これは設定例であり、実行環境の準備や導入方法はQuick Startへのリンクを参照してください。

## 変更履歴

- 2026-12-28: 初回登録
