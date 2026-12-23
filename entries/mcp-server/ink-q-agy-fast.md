---
name: "agy-fast"
genre: "mcp-server"
url: "https://github.com/INK-Q/agy-fast"
repo: "INK-Q/agy-fast"
license: "MIT"
stars: 6220
language: "TypeScript"
created: "2026-11-19"
updated: "2026-12-21"
forks: 314
open_issues: 14
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 3985
archived: false
flags: ["unverified"]
risk_notes: "投稿の約34%・40%という削減値はREADMEの33.7%・39.7%と概ね一致する。作者の測定結果であり、独立した再現性は未確認。日本語の機能対応範囲は添付READMEでは不明。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/hsianghui/status/2133938111596093756"]
fetched_at: "2026-12-23T09:59:35.008027+00:00"
---

# agy-fast

## 出来ること

- Google Antigravity向けのローカルMCPプラグイン。検索、シンボル概要取得、複数ファイルの編集、ビルド・テスト確認をまとめて実行し、セッション開始時にワークスペースの概要を渡す。標準MCPホスト向けの単独サーバー起動も案内されている。

## 目的・背景

- 作者はツール呼び出しの集約で待ち時間と転送量を抑える設計と説明している。READMEでは10アクション当たりのLLMターン数33.7%、ツール返却データのアップロード39.7%の削減を報告している。独立実測は未確認。

## 依存関係

- Node.js 20以上が必要。dist/にビルド済みESMが同梱され、npm installは不要とされる。ripgrepは任意で、未導入時はNode.jsによる検索に切り替わる。

## 実行条件

- READMEの対象OSはmacOS、Linux、Windows。Antigravity CLI、Desktop 2.0、IDE向け。単独MCP利用には標準MCPホストを使用する。ライセンスはMIT。更新は既定で通知のみ。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Node.js 20以上を用意し、READMEに示された `npx -y agy-fast install` を実行する。Desktop 2.0 / IDEでは Customizations → Installed で有効化を確認し、新しいセッションを開始する。標準MCPホストでは command を `npx`、args を `["-y", "agy-fast", "mcp"]` に設定する。

## 変更履歴

- 2026-12-23: 初回登録
