---
name: "Hermes Kanban Bridge"
genre: "coding-agent"
url: "https://github.com/GumbyEnder/hermes-kanban"
repo: "GumbyEnder/hermes-kanban"
license: "unknown"
stars: 275
language: "Python"
created: "2026-04-22"
updated: "2026-07-30"
forks: 20
open_issues: 7
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 1613
archived: false
flags: ["unverified"]
risk_notes: "READMEには「fully local, fully private」「no cloud dependencies」とある一方、別マシン接続時に全インターフェースへバインドする説明もある。ネットワーク公開範囲やセキュリティ条件の詳細は添付READMEだけでは確認できない。README記載のテスト結果は作者の報告で、独立検証ではない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/GitTrend0x/status/2138485385965547806"]
fetched_at: "2026-12-31T18:51:32.467568+00:00"
---

# Hermes Kanban Bridge

## 出来ること

- READMEによると、Hermesから目標をカンバン形式に分解し、カード移動・メタデータ更新・状態照会を行える。日次スタンドアップと週次レビューにも対応し、Obsidian内のMarkdownファイルをobsidian-kanbanプラグインで表示する。

## 目的・背景

- Hermesのプロジェクト管理をObsidian Vault内のカンバンと連携するためのブリッジ。READMEはローカル運用を掲げている。

## 依存関係

- README記載の要件は、Obsidian 1.4.0以降（デスクトップのみ）、プラグインのビルド用Node.js 18以降、obsidian-kanbanプラグイン、スキル対応のHermes agent。別マシンから接続する場合はネットワーク設定が必要。

## 実行条件

- READMEの手順ではObsidian内でブリッジプラグインを有効化し、既定ポート27124でREST APIを起動する。HermesとObsidianが別マシンの場合はObsidian側のLANまたはTailscale IPを指定し、ファイアウォール設定を行うよう案内している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手動導入手順: `plugin`で`npm install`と`npm run build`を実行し、生成物の`main.js`と`manifest.json`をVaultの`.obsidian/plugins/hermes-kanban-bridge/`へコピーする。obsidian-kanbanを導入してObsidianで両プラグインを有効化し、`skills/*.md`を`~/.hermes/profiles/frodo/skills/productivity/`へコピーする。

## 変更履歴

- 2026-12-31: 初回登録
