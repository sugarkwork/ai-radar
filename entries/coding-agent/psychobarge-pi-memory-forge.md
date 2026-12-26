---
name: "pi-memory-forge"
genre: "coding-agent"
url: "https://github.com/psychobarge/pi-memory-forge"
repo: "psychobarge/pi-memory-forge"
license: "MIT"
stars: 10
language: "TypeScript"
created: "2026-12-07"
updated: "2026-12-16"
forks: 1
open_issues: 0
commits_30d: 16
commit_cadence: "weekly"
commits_90d: 16
size_kb: 73
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/GitTrend0x/status/2133094996874027482"]
fetched_at: "2026-12-26T07:01:44.450386+00:00"
---

# pi-memory-forge

## 出来ること

- Piにプロジェクト単位の記憶を追加する拡張。エージェントは好み、修正内容、プロジェクト上の注意点などを事実ごとのMarkdownファイルに保存し、1行ずつの索引 `MEMORY.md` をシステムプロンプトへ注入する。`/memory` で保存内容やフォルダを確認し、プロジェクト単位で有効・無効を切り替えられる。READMEでは、記憶ファイル自体は自動注入されず、関連時にエージェントが読む設計と説明されている。

## 目的・背景

- Claude Codeの自動記憶を参考に、Piのセッションをまたいでプロジェクトの好み、訂正、注意点を保持するための拡張。READMEによると、エージェントが自発的に記憶を保存する頻度はモデルに依存し、確実に保存させたい場合は「remember that…」と伝える。

## 依存関係

- Pi拡張として動作する。READMEのバッジにはNode.js `>=22.18` とある。

## 実行条件

- Piに `pi install npm:pi-memory-forge@beta` または `pi install git:github.com/psychobarge/pi-memory-forge` でインストールし、再起動または `/reload` で有効化する。設定はグローバルの `~/.pi/agent/pi-memory-forge.json` と、信頼済みプロジェクト用の `.pi/pi-memory-forge.json` に置ける。`PI_MEMORY_FORGE_DISABLE=1` を設定すると拡張は無効になる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `pi install npm:pi-memory-forge@beta` を実行する（またはGitHub指定でインストール）。
2. Piを再起動するか `/reload` を実行する。
3. 記憶させたい内容をエージェントに伝える。確認や管理には `/memory` を使う。

## 変更履歴

- 2026-12-26: 初回登録
