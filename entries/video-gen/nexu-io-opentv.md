---
name: "OpenTV"
genre: "video-gen"
url: "https://github.com/nexu-io/opentv"
repo: "nexu-io/opentv"
license: "Apache-2.0"
stars: 1785
language: "TypeScript"
created: "2026-12-14"
updated: "2026-12-20"
forks: 370
open_issues: 44
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 127143
archived: false
flags: ["unverified"]
risk_notes: "映像品質、制作費削減率、収益に関する宣伝上の主張は未確認。Linux向け配布物のリンクは添付READMEでは確認できない。"
type: "repo"
added: "2026-12-21"
first_seen: "2026-12-21"
sources: ["https://x.com/AKhomssi/status/2134607494043324784"]
fetched_at: "2026-12-21T00:33:17.878032+00:00"
---

# OpenTV

## 出来ること

- READMEによると、縦型ショートドラマやモーションコミックの制作を支援する。キャンバスでの工程管理、キャラクターやスタイルの固定、ショット生成、音声・字幕の組み込み、タイムライン編集を扱う。MCP経由でCodexやClaude Codeなどから操作できると説明されている。

## 目的・背景

- 脚本の分解から映像の編集・書き出しまでをローカル中心の制作環境で進めるためのツール。READMEでは制作工程をMCPツールとスキルとしてコーディングエージェントに公開する構成を紹介している。

## 依存関係

- ソースからの起動にはNode.js 22.19.0以上、FFmpeg、FFprobeが必要。生成工程では利用するモデルに応じて外部サービスの認証情報が必要になる。READMEはBYOKまたはOpenDesign Goでの利用を案内している。

## 実行条件

- READMEはmacOS、Windows、Linux向けデスクトップアプリを案内し、macOSのApple silicon・Intel向けとWindows x64向けの配布リンクを掲載している。ソース起動とMCP設定の手順も記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのソース起動手順に従い、Node.js 22.19.0以上とFFmpeg／FFprobeを用意する。

```sh
git clone https://github.com/nexu-io/opentv.git
cd opentv && npm install && npm run build
cd desktop && npm install && npm run dev
```

Codexとの接続はリポジトリのルートで以下を実行する。

```sh
npm run setup -- --host codex
npm run mcp:check
```

READMEには接続後、`opentv://skills/short-drama` を参照して制作を依頼する例がある。

## 変更履歴

- 2026-12-21: 初回登録
