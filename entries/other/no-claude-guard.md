---
name: "no-claude/guard (no-anthropic)"
genre: "other"
url: "https://github.com/no-claude/guard"
repo: "no-claude/guard"
license: "MIT"
stars: 16
language: "TypeScript"
created: "2026-12-20"
updated: "2026-12-20"
forks: 0
open_issues: 0
commits_30d: 9
commit_cadence: "weekly"
commits_90d: 9
size_kb: 148
archived: false
flags: []
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/NFT_Chen/status/2135147254990491764"]
fetched_at: "2026-12-22T12:12:10.804753+00:00"
---

# no-claude/guard (no-anthropic)

## 出来ること

- READMEでは、`npx no-anthropic` CLI、POSIX shellスクリプト、Webジェネレーター、GitHub Actionを使い、リポジトリ等にClaude Code向け設定やクローラー向け設定を加える方法を紹介しています。例として、`npx no-anthropic on --mode soft`、`npx no-anthropic sync-ips --format nginx`、Claude Codeの`.claude/settings.json`・`.claudeignore`、`robots.txt`・`tdmrep.json`、GitHub ActionによるPRチェックが挙げられています。これらはREADMEの機能説明であり、独立した動作確認を示すものではありません。

## 目的・背景

- READMEは、ライセンスへの宣言だけではrobots.txtやネットワーク層のIP制御、Claude Code向け設定などを構成できない点と、複数コントリビューターやGPL系ライセンスの再ライセンスに伴う懸念を挙げています。READMEの説明ではsoft modeは既存ライセンスを保持し、strict modeはMITNC-1.0へ置き換える設計です。

## 依存関係

- READMEはCLIを「0 runtime dependencies」と説明しています。

## 実行条件

- READMEの例ではNode.js向けに`npx no-anthropic`を使います。Node.jsがない場合のPOSIX shell例として、`curl -fsSL https://raw.githubusercontent.com/no-claude/guard/main/scripts/no-claude.sh | sh -s -- --mode soft`も掲載されています。GitHub Actionの例は`ubuntu-latest`上で実行します。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の例: `npx no-anthropic`で対話式ウィザードを起動するか、`npx no-anthropic on --mode soft`でsoft modeを有効にします。Nginx向けIP設定の生成例は`npx no-anthropic sync-ips --format nginx`です。READMEは`sync-ips`がAnthropicの`https://claude.com/crawling/bots.json`からCIDRを取得すると説明しています。

## 変更履歴

- 2026-12-22: 初回登録
