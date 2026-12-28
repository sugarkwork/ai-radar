---
name: "Strata (bodhi37 fork)"
genre: "model-serving"
url: "https://github.com/bodhi37/strata"
repo: "bodhi37/strata"
license: "MIT"
stars: 12
language: "C++"
created: "2026-10-05"
updated: "2026-10-25"
forks: 0
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 100
size_kb: 31517
archived: false
flags: ["unverified"]
risk_notes: "速度・必要メモリの値はREADMEに記載された投稿者の報告で、独立した実測ではありません。実行設定には投稿者環境向けのパスが含まれ、補助ツールにもハードコードされたパスがあるとREADMEに記載されています。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/ai_hakase_/status/2130846219895177702"]
fetched_at: "2026-12-28T07:42:27.664773+00:00"
---

# Strata (bodhi37 fork)

## 出来ること

- READMEでは、Qwen3.8-Flash-NextをローカルPCで動かすStrataのforkとして説明されています。NVMe読み込み、RAMのhot tier、VRAM sliceを組み合わせたオフロードや、prefill・decodeの並列化、テレメトリ機能を追加したと記載されています。

## 目的・背景

- READMEは、元のStrataが最低64GB RAMと12GB VRAMを必要とすると説明し、このforkではNVMeオフロード等を追加して32GB RAMと12GB VRAMでの実行を目指したと述べています。必要条件や速度はREADME記載の説明・計測報告です。

## 依存関係

- READMEの実行手順では、NVMe SSDを含む環境を想定し、engineがメモリtierをmlockするためcap_ipc_lockが必要とされています。READMEには、設定ファイルのパスが作者の環境向けで、補助ベンチツールにもハードコードされたパスがあると記載されています。

## 実行条件

- README記載の作者環境はRyzen 9 9900X、RTX 4070S 12GB、32GB DDR5、NVMe SSDです。手順はbuild-engine.shでビルドし、hill/srv-uni.sh CFG PORTでサーバーを起動するものです。ビルドスクリプトはcap_ipc_lock設定のためsudoを要求するとREADMEにあります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEに記載の手順: build-engine.shでビルドし、hill/srv-uni.sh CFG PORTで起動します。例示設定はhill/cfg-unify-best.jsonですが、パスは作者の環境向けとされています。

## 変更履歴

- 2026-12-28: 初回登録
