---
name: "Mesh Repair MCP"
genre: "mcp-server"
url: "https://github.com/alphadl/mesh-repair-mcp"
repo: "alphadl/mesh-repair-mcp"
license: "MIT"
stars: 172
language: "Python"
created: "2026-11-28"
updated: "2026-12-21"
forks: 0
open_issues: 0
commits_30d: 53
commit_cadence: "daily"
commits_90d: 53
size_kb: 16603
archived: false
flags: ["unverified"]
risk_notes: "README記載の手順・結果はこの確認では実行しておらず、実用性と再現性は未確認です。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/hsianghui/status/2135062255717020107"]
fetched_at: "2026-12-21T23:02:41.906484+00:00"
---

# Mesh Repair MCP

## 出来ること

- 公式READMEは、CADエクスポートを検査し、コピーを修復して保存後に再検査するツールとして説明しています。重複面の除去、法線の向きの修正、許容誤差を超えた穴による納品ブロックなどの例があります。これらはREADME記載の機能・例であり、独立した実機評価ではありません。

## 目的・背景

- CADエージェントが出力したメッシュを図面条件と照合し、問題のあるエクスポートを検出して修復またはブロックする用途として紹介されています。

## 依存関係

- Codex、Claude Code、Cursor、VS Codeで使う場合、READMEはuvがPATH上に必要としています。

## 実行条件

- READMEのクイック実行例は`uvx --from mesh-repair-mcp==0.6.0`を使用します。サンプルフォルダーで実行する例では、`bracket.stl`と`drawing.json`を入力し、`bracket-review/report.html`、`report.json`、`repaired.stl`を出力すると説明されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の例：`uvx --from mesh-repair-mcp==0.6.0 mesh-repair auto bracket.stl --contract drawing.json`。実行後、`bracket-review/report.html`を開いて前後の表示を確認する手順です。

## 変更履歴

- 2026-12-22: 初回登録
