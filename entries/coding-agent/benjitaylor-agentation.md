---
name: "Agentation"
genre: "coding-agent"
url: "https://github.com/benjitaylor/agentation"
license: "unknown"
repo: "benjitaylor/agentation"
stars: 5714
forks: 457
open_issues: 34
size_kb: 6408
language: "TypeScript"
created: "2026-01-18"
updated: "2026-12-05"
archived: false
commits_30d: 1
commits_90d: 6
commit_cadence: "monthly"
flags: ["unverified"]
risk_notes: "GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-21"
first_seen: "2026-12-21"
sources: ["https://x.com/AKhomssi/status/2134622845435088966"]
fetched_at: "2026-12-21T00:01:45.828914+00:00"
---

# Agentation

## 出来ること

- Webページの要素やテキスト、領域に注釈を付け、セレクター・位置・文脈を含むMarkdownをコピーできる。複数選択、対応アニメーションの一時停止、同一オリジンのiframeやopen shadow root内の要素選択に対応するとREADMEは説明している。MCP経由でエージェントへの直接同期も設定できる。

## 目的・背景

- UIの修正箇所を自然言語だけで説明する際の曖昧さを減らす。作者は要素のセレクターや位置をコーディングエージェントに渡し、該当コードの探索に利用する方法を説明している。

## 依存関係

- READMEによるとReactのpeer dependencies以外にランタイムライブラリは不要。直接同期する場合はagentation-mcpをMCPクライアントに登録する。

## 実行条件

- React 18以上とデスクトップブラウザーが必要。モバイルは非対応とREADMEに明記されている。ライセンスはPolyForm Shield 1.0.0。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `npm install agentation -D` を実行する。
2. `import { Agentation } from 'agentation';` で読み込み、アプリに `<Agentation />` を配置する。
3. デスクトップブラウザーでツールバーを有効にし、要素をクリックして注釈を追加する。
4. 構造化された出力をコピーしてエージェントに渡す。直接同期する場合はMCPクライアントに `npx -y agentation-mcp server` を登録する。

## 変更履歴

- 2026-12-21: 初回登録
