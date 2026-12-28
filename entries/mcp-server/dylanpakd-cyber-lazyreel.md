---
name: "LazyReel"
genre: "mcp-server"
url: "https://github.com/dylanpakd-cyber/lazyreel"
repo: "dylanpakd-cyber/lazyreel"
license: "MIT"
stars: 35
language: "JavaScript"
created: "2026-05-24"
updated: "2026-05-29"
forks: 4
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 1538
archived: false
flags: ["unverified"]
risk_notes: "「21B+ views」「83%」などの規模・検証に関する主張はREADME上の説明で、独立確認していません。入力されたREADMEは末尾が途中で切れているため、記載範囲に基づいています。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/beautysheep1/status/2137412728998519048"]
fetched_at: "2026-12-28T08:23:43.479604+00:00"
---

# LazyReel

## 出来ること

- READMEによると、MCPサーバーはニッチ別の短尺動画分析、TikTok動画例の検索、動画フォーマットの分析、制作ブリーフやフック案の作成、冒頭3秒の分析、コピーの改善を提供します。加えて6つの動画制作向けskillsを同梱すると説明されています。これらの機能や分析効果はREADMEの説明に基づき、独立には確認していません。

## 目的・背景

- 短尺動画やアプリ広告の分析をもとに、マーケティング動画の企画・制作ブリーフをエージェントに提供することを目的とするリポジトリです。READMEは、実動画リンクと分析データを使うこと、生成ツールとは別の調査・企画レイヤーとして動作することを説明しています。

## 依存関係

- READMEの手動導入手順ではNode.jsで `mcp/build/index.js` を実行し、ローカル実行では `npm install` と `npm run build` を使います。プラグイン導入ではプリコンパイル済みの `mcp/build/server.mjs` を使うと記載されています。READMEにはNode.jsの対応バージョンが記載されていません。

## 実行条件

- READMEに示された手動導入では、リポジトリをcloneして `mcp` ディレクトリで依存関係を導入・ビルドし、MCPクライアントにサーバーを登録します。プラグイン導入後は `LAZYREEL_TOKEN` を設定してクライアントを再読み込みする手順が示されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Claude Codeで使う場合、README記載の手順は `git clone https://github.com/dylanpakd-cyber/lazyreel ~/lazyreel`、`cd ~/lazyreel/mcp`、`npm install && npm run build`、続けて `claude mcp add lazyreel --scope user -- node "$(pwd)/build/index.js"` です。導入後、エージェントに `get_status` を呼び出すよう依頼して状態を確認します。

## 変更履歴

- 2026-12-28: 初回登録
