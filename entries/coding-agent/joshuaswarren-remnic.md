---
name: "Remnic"
genre: "coding-agent"
url: "https://github.com/joshuaswarren/remnic"
repo: "joshuaswarren/remnic"
license: "MIT"
stars: 258
language: "TypeScript"
created: "2026-02-05"
updated: "2026-12-26"
forks: 30
open_issues: 82
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 117877
archived: false
flags: ["unverified"]
risk_notes: "READMEで確認できる導入手順はリポジトリ全体のもので、Pi専用の設定・導入手順や @remnic/plugin-pi の提供内容は、取得済みREADME本文では確認できない。機能説明は作者による記載で、独立した動作検証ではない。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/GitTrend0x/status/2136718747243078143"]
fetched_at: "2026-12-26T21:48:41.190830+00:00"
---

# Remnic

## 出来ること

- READMEは、Remnicをローカル優先のAIエージェント向けメモリ・コンテキスト基盤と説明している。メモリ記録はYAML frontmatter付きのMarkdownファイルとしてディスクに保存され、ローカルJSON・SQLite状態も利用する。READMEに列挙されたOpenClaw、Claude Code、Codex CLI、Cursor、ChatGPT（developer mode）、Hermes、Replit、Pi、omp、Factory Droid、MCPクライアント間で同じストアを読み書きする設計。会話の監視による知識抽出と必要時のコンテキスト注入、BM25・ベクトル検索・再ランキングによる検索、グラフ再呼び出し、メモリ価値スコア、結果ごとの出典情報も説明されている。これらはREADME上の機能説明であり、独立検証結果ではない。

## 目的・背景

- READMEは、エージェントごとに分かれた記憶を一つのローカルストアで共有し、ユーザーがメモリファイルを直接確認・編集・バージョン管理できることを掲げている。

## 依存関係

- READMEの導入例は `pnpm install --frozen-lockfile` と `pnpm exec playwright install chromium` を示す。詳細な依存一覧や対応バージョンは、取得済みREADME本文からは確認できない。

## 実行条件

- READMEには、合成データのサポートパスポート・リプレイを起動する例として、リポジトリをcloneし依存関係を導入した後に `npm run demo:support-passport:replay` を実行する手順がある。モデル連携を使うライブ例では設定ファイルを指定して `npm run demo:support-passport:live` を実行する。既存OpenClaw環境向けの例ではgateway、HTTP bridge、認証トークン等を設定する。これらはREADME掲載のサポートパスポート機能の例であり、Piプラグイン固有の実行条件は確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README掲載のリプレイ手順: `git clone https://github.com/joshuaswarren/remnic.git`、`cd remnic`、`pnpm install --frozen-lockfile`、`pnpm exec playwright install chromium`、`npm run demo:support-passport:replay`。表示されたloopback URLを開く。READMEはこのリプレイが合成データを使い、画面上で合成リプレイと表示すると説明している。

## 変更履歴

- 2026-12-26: 初回登録
