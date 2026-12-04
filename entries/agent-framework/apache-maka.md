---
name: "Apache Maka"
genre: "agent-framework"
url: "https://github.com/apache/maka"
repo: "apache/maka"
license: "Apache-2.0"
stars: 6021
language: "Rust"
created: "2026-05-27"
updated: "2026-11-29"
forks: 583
open_issues: 310
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 292215
archived: false
flags: ["unverified"]
risk_notes: "対応する自然言語と日本語対応はREADMEで確認できない。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/ruyi3699/status/2120177162775154995"]
fetched_at: "2026-11-30T00:08:54.646554+00:00"
---

# Apache Maka

## 出来ること

- ターミナルとデスクトップで動作するローカル優先のエージェント環境。バックグラウンドのRust Runtime Hostがモデル実行、サンドボックス、権限、SQLite状態を管理し、実行・承認・ツール受領の記録を保持するとREADMEに記載されている。

## 目的・背景

- ターミナル／デスクトップの作業環境と実行基盤を統合し、実行や承認、ツール利用の記録を残すことを目的とする構成がREADMEに説明されている。

## 依存関係

- README記載の前提条件はRust stable、Node.js 24以降（CIは26）、npm、just。ネイティブComputer UseにはmacOSでXcode Command Line Tools、LinuxでX11開発ライブラリも必要。

## 実行条件

- READMEのQuick startは `git clone https://github.com/apache/maka.git`、`cd maka`、`just setup`、`just run`。`just run`はターミナル作業環境を起動し、`~/.maka/application/host` のローカルHostに接続または起動する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Rust stable、Node.js 24以降、npm、justを用意し、README記載のQuick startコマンドを実行する。別のState Rootを使う場合は `--root <path>` を指定できる。

## 変更履歴

- 2026-12-04: 初回登録
