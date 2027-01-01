---
name: "Quotio"
genre: "coding-agent"
url: "https://github.com/nguyenphutrong/quotio"
repo: "nguyenphutrong/quotio"
license: "MIT"
stars: 4943
language: "Rust"
created: "2025-12-24"
updated: "2026-12-30"
forks: 337
open_issues: 139
commits_30d: 11
commit_cadence: "weekly"
commits_90d: 100
size_kb: 96758
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/tetumemo/status/2138885466225262826"]
fetched_at: "2027-01-01T13:54:08.918743+00:00"
---

# Quotio

## 出来ること

- READMEによると、AIプロバイダーの利用枠とリセット時刻を表示し、対応するOAuth・APIキー・CLI・ネイティブの認証情報を使ってアカウントを管理できる。CLIProxyAPIの起動・監視・ルーティング管理、Claude Code、Codex CLI、Amp、OpenCode、Factory Droidの設定にも対応すると説明されている。表示手段はmacOSアプリ、ターミナル、JSON出力、ローカルREST API。

## 目的・背景

- AIコーディング利用状況を確認し、アカウントやローカルツールをまとめて管理するためのmacOSアプリとRust CLI。READMEは、認証情報をQuotioのホスト型サービス経由で送信せずに利用できると説明している。

## 依存関係

- READMEの導入手順はHomebrewまたはnpmを利用する。npm配布CLIにはネイティブバイナリが含まれ、Rustツールチェーンは不要と記載。その他の実行時依存関係はREADMEに明記なし。

## 実行条件

- macOSアプリはmacOS 14以降。CLIはmacOS（Apple Silicon・Intel）およびLinux x64に対応するとREADMEに記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- CLIは `npm install --global quotio` または `brew install nguyenphutrong/tap/quotio` で導入し、`quotio usage` で利用状況を表示する。macOSアプリは同じHomebrewコマンドで導入できる。

## 変更履歴

- 2027-01-01: 初回登録
