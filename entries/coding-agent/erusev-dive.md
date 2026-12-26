---
name: "Dive"
genre: "coding-agent"
url: "https://github.com/erusev/Dive"
repo: "erusev/Dive"
license: "MIT"
stars: 10
language: "Swift"
created: "2026-12-21"
updated: "2026-12-23"
forks: 0
open_issues: 0
commits_30d: 40
commit_cadence: "daily"
commits_90d: 40
size_kb: 7526
archived: false
flags: ["unverified"]
risk_notes: "公式README記載の試作段階の説明です。実機での動作や投稿内のデモ映像は独立確認していません。READMEは操作ミスの可能性と、取り消せない操作の近くで使わないことを案内しています。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/twryunosuke/status/2135950342680428766"]
fetched_at: "2026-12-26T22:53:30.339135+00:00"
---

# Dive

## 出来ること

- 音声で依頼すると、ローカルのHolo4がメインディスプレイのスクリーンショットを見て次のクリックや文字入力を選び、Diveが操作して再度スクリーンショットを取得する流れをタスク完了まで繰り返します。英語のみ対応です。READMEは試作段階で、クラウドエージェントより遅く不正確と説明しています。

## 目的・背景

- READMEはDiveを、Mac向けの完全ローカルなSkydive代替と説明しています。

## 依存関係

- Holo4（H Companyのオープンモデル）をLlama上でローカル実行します。別のサーバーまたはモデルを使う場合は `DIVE_BASE_URL` と `DIVE_MODEL` を設定します。

## 実行条件

- Apple silicon搭載Mac、macOS 26、メモリ32 GB以上が必要で、Maxチップ推奨です。ソースからビルドする場合はXcode 26以降が必要です。

対応言語: 英語のみ。（出典: https://github.com/erusev/Dive）
日本語対応: READMEの記載では英語のみを理解し、日本語対応は確認できない。（出典: https://github.com/erusev/Dive）

## 最短手順

- [Releases](https://github.com/erusev/Dive/releases/latest)からダウンロードして開き、Setupに従います。右Optionキーを押しながら依頼を話し、離すと実行します。停止はEscキーです。ソースからは `scripts/build_app.sh` でビルドし、`open build/Dive.app` で起動できます。

## 変更履歴

- 2026-12-26: 初回登録
