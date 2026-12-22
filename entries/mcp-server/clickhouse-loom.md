---
name: "ClickHouse Loom"
genre: "mcp-server"
url: "https://github.com/ClickHouse/loom"
flags: ["unverified"]
risk_notes: "unverified。機能と制約はREADMEの説明に基づき、実用性・再現性は未確認。ClickHouseの公式サポート対象製品ではない。"
repo: "ClickHouse/loom"
stars: 371
forks: 92
open_issues: 319
size_kb: 447813
language: "Python"
created: "2026-10-08"
updated: "2026-12-22"
archived: false
license: "Apache-2.0"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/RealMarvelX/status/2122538023455719442"]
fetched_at: "2026-12-22T13:37:10.840228+00:00"
---

# ClickHouse Loom

## 出来ること

- READMEによると、MCP経由でコーディングエージェントがメモリ、コード索引、文書検索、意思決定記録、実行履歴を利用できる。Claude CodeとCodexのプラグインは編集前に関連メモリを表示する。Cursorには同等のフックがなく、コードツール経由で読む。

## 目的・背景

- セッションをまたいで知識を共有し、コード変更後に古くなったメモリを識別する。検知はコミットの索引作成後に行われ、未コミット・未プッシュの編集は反映されない。コード定義に紐づかない事実はリポジトリ変更時にも再検査されない。

## 依存関係

- Loom Liteは組み込みchDBとKeeperを使用する。npm起動にはNode.js 22.15以降または23.11以降が必要で、初回にPython 3.13を導入する。uvxまたはpipxではPython 3.12/3.13向けの起動方法が記載されている。

## 実行条件

- Loom Liteは最低4 GiBのメモリを要求する。Docker、別のDBサーバー、起動時のAPIキーは不要とREADMEに記載。チーム向けにはDockerやKubernetesでの配置も案内されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のnpm方式では `npx @clickhouse/loom-lite` で起動する。MCPエンドポイントは `/mcp`、データ保存先は `~/.loom/lite`。ログイン時のサービス起動を設定する場合は `npx @clickhouse/loom-lite service install` を使用する。

## 変更履歴

- 2026-12-22: 初回登録
