---
name: "Blockworld"
genre: "mcp-server"
url: "https://github.com/techleadhd/blockworld"
repo: "techleadhd/blockworld"
license: "unknown"
stars: 21
language: "HTML"
created: "2026-07-13"
updated: "2026-07-13"
forks: 6
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 876
archived: false
flags: ["unverified"]
risk_notes: "GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/cutetoxicguy/status/2131841266623340724"]
fetched_at: "2026-12-27T07:42:11.241692+00:00"
---

# Blockworld

## 出来ること

- MCPツールでボクセルブロックを配置し、Three.jsビューアーで構築の様子をライブ表示する。READMEには、箱・円柱・円錐・球・チューブ形状の配置、ミラー、領域削除、素材一覧などのツールが記載されている。球とチューブも描画時は立体メッシュではなく、サーバー側でキューブにラスタライズされると説明されている。

## 目的・背景

- エージェントが形状を指定してボクセル世界を構築できるようにするプロジェクト。READMEでは、エージェントが知識を持ち、サーバーが操作手段を提供し、Markdownスキルが構築内容の指針を与える構成としている。

## 依存関係

- READMEの実行手順は `npm install`。ビューアーはThree.jsをCDNから読み込み、ビルド手順は不要と記載されている。

## 実行条件

- README記載の手順では、`npm run viewer` でビューアーを起動し、エージェント側にはNode.jsで `server.js` を起動するMCPサーバー設定を追加する。サーバーはWebSocketでビューアーへ更新を送る。READMEにはNode.jsの最低バージョンや対応OSの記載はない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. リポジトリで `npm install` を実行する。
2. `npm run viewer` でビューアーを起動する。READMEによると、初期表示にはモックの城があり、URLに `?live` を付けると表示を抑制できる。
3. エージェントのMCP設定に `command: "node"` と `args: ["/absolute/path/to/blockworld/server.js"]` を指定する。
4. `world_info` を先に呼び、素材や配置ツールを使って構築する。

## 変更履歴

- 2026-12-27: 初回登録
