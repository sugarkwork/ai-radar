---
name: "memsaga"
genre: "coding-agent"
url: "https://github.com/grimmerk/memsaga"
repo: "grimmerk/memsaga"
license: "MIT"
stars: 25
language: "Rust"
created: "2026-10-13"
updated: "2026-11-25"
forks: 0
open_issues: 17
commits_30d: 48
commit_cadence: "daily"
commits_90d: 100
size_kb: 5483
archived: false
flags: ["unverified"]
risk_notes: "添付READMEは途中で切れており、インストール手順の詳細は確認できない。作者はmacOSで日常利用、LinuxはCIとコンテナでテスト済みと記載しているが、独立した実用・再現性確認ではない。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/RealMarvelX/status/2122254503424504097"]
fetched_at: "2026-12-21T19:57:29.479927+00:00"
---

# memsaga

## 出来ること

- Claude Codeの設定ディレクトリ内のメモリ、CLAUDE.md、スキル等や、指定した別のファイルを、ユーザーが所有するGitリポジトリに履歴として保存する。READMEによると、Claude Codeの返信ターン終了時に変更をコピーしてコミットし、originがあればプッシュする。別マシンやリモート側の編集を稼働中のファイルへ反映する双方向同期も説明されている。

## 目的・背景

- READMEは、Claude Codeのメモリやグローバル設定ファイルには通常履歴がなく、後の編集で以前の内容を失う場合があることを背景として挙げる。memsagaはこれらをGit履歴に残し、変更の確認や復元を可能にすることを目的としている。

## 依存関係

- READMEが説明する対象はClaude Codeのファイルで、データリポジトリには通常のGitリポジトリを使う。originリモートがある場合に自動プッシュする。README冒頭の抜粋から、それ以外の依存関係は確認できない。

## 実行条件

- READMEではClaude Codeのみを現在の情報源としており、他エージェント・情報源はロードマップ上としている。作者はmacOSで日常利用中、LinuxはCIとコンテナでテスト済みと記載している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 添付READMEの取得範囲にはインストール手順の本文が含まれていないため、具体的な導入手順は記載できない。READMEはClaude Code連携インストール、手動インストール、更新方法への案内を掲げている。

## 変更履歴

- 2026-12-22: 初回登録
