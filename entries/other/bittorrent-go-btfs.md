---
name: "go-btfs"
genre: "other"
url: "https://github.com/bittorrent/go-btfs"
repo: "bittorrent/go-btfs"
license: "unknown"
stars: 305
language: "HTML"
created: "2021-12-14"
updated: "2025-10-09"
forks: 99
open_issues: 3
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 265166
archived: false
flags: ["unverified"]
risk_notes: "READMEの手順と機能説明は掲載資料に記載された内容であり、実機での動作や効果は独立確認していない。添付READMEはBTFS 4.0を説明している。ライセンス条件は添付READMEから確認できない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/joejossy_12/status/2131698836183613618"]
fetched_at: "2026-12-27T10:27:20.251377+00:00"
---

# go-btfs

## 出来ること

- READMEはBTFSをブロックチェーン技術とP2P転送を使う分散ファイルストレージシステムと説明し、複数のノードにファイルを保存できるとしている。READMEに記載された機能説明であり、実際の性能・安全性は独立確認していない。

## 目的・背景

- READMEでは、BTFSを分散型のファイル保存・共有基盤として説明し、BTTCとの連携やマルチチャネル決済にも触れている。これらはREADMEの説明に基づく。

## 依存関係

- 添付READMEには、ソースビルドに必要な依存関係の詳細が含まれていない。

## 実行条件

- READMEによるとLinux、macOS、Windowsで実行でき、推奨メモリは2 GB以上、最低1 GB程度。メモリが少ない環境では安定しない場合があると記載されている。ソースからのコンパイルはmacOSおよびUnix系のみ対応とされる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのtestnet例では、まず `btfs init -p storage-host-testnet` で初期化し、続いて `btfs daemon --chain-id 1029` でデーモンを起動する。初回起動時はノードアカウントの作成やBTTのgas残高が必要とREADMEに記載されている。手順の実行結果は独立確認していない。

## 変更履歴

- 2026-12-27: 初回登録
