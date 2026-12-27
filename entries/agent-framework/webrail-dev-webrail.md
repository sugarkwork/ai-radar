---
name: "webrail"
genre: "agent-framework"
url: "https://github.com/webrail-dev/webrail"
repo: "webrail-dev/webrail"
license: "MIT"
stars: 1
language: "TypeScript"
created: "2026-12-09"
updated: "2026-12-26"
forks: 0
open_issues: 0
commits_30d: 52
commit_cadence: "daily"
commits_90d: 52
size_kb: 2463
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿は `npx webrail init` で無料APIキーを申請すると述べる一方、READMEは公開サイトでローカル利用する場合はサインアップ不要と記載。投稿の月5,000 creditsという枠はREADMEに見当たらず、条件は確認できない。 投稿にある月5,000 creditsの無料枠は添付READMEで確認できず、条件は不明。投稿は初期化時に無料APIキーを申請するとしているが、READMEは公開サイトでローカル利用ならサインアップ不要と記載しており、利用条件に食い違いがある。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/OharaNiko/status/2131253001495204171"]
fetched_at: "2026-12-27T21:08:18.491468+00:00"
---

# webrail

## 出来ること

- READMEでは、Webページの構造化データ読み取り、フォーム入力、サイト上の操作を行い、直接HTTPSで処理できない場合はローカルブラウザーを起動すると説明している。MCP接続、サイト・アクションの検索、実行、スキャン、操作の記録と再利用も案内されている。

## 目的・背景

- READMEは、繰り返しのWeb操作でAI実行コストや待ち時間を減らすことを目的として掲げている。速度、トークン、メモリーの比較値はREADMEに記載された作者側のベンチマーク報告であり、独立測定ではない。

## 依存関係

- READMEの利用例は `npx -y webrail` を使う。Claude Code、Codex CLI、Cursor等とのMCP接続例がある。ローカルブラウザーが必要なページでは自動起動すると説明されている。

## 実行条件

- READMEにはNode.js経由の `npx` コマンド例が記載されている。公開サイトのローカル利用はサインアップ不要とREADMEにある。ベンチマーク環境としてmacOS arm64の記載があるが、全対応OSや必要なNode.js版は添付部分から確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、公開URLの読み取りは `npx -y webrail read https://en.wikipedia.org/wiki/HTTP`、登録済みアクションの実行は `npx -y webrail run allbirds.com search_products --query "runner" --limit 5`。利用可能なサイトとアクションは `npx -y webrail discover` で調べる。

## 変更履歴

- 2026-12-27: 初回登録
