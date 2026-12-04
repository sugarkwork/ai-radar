---
name: "Context7"
genre: "mcp-server"
url: "https://github.com/upstash/context7"
repo: "upstash/context7"
license: "MIT"
stars: 65800
language: "TypeScript"
created: "2025-03-26"
updated: "2026-12-02"
forks: 3299
open_issues: 73
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 53453
archived: false
flags: []
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
risk_notes: ""
sources: ["https://x.com/omnisc1entt/status/2128276974661468606"]
fetched_at: "2026-12-03T01:17:13.338065+00:00"
---

# Context7

## 出来ること

- READMEによると、Context7はライブラリの最新・バージョン別ドキュメントとコード例を取得し、コーディングエージェントのコンテキストへ渡す。CLI＋Skills方式とMCP方式がある。READMEは古い情報や存在しないAPIに基づく回答を避ける用途を説明しているが、その効果の独立した実測はここでは確認していない。

## 目的・背景

- READMEは、LLMが古い、または一般的なライブラリ情報に依存すると、古いコード例や存在しないAPIを提示しうることを背景として挙げ、利用中のライブラリに合わせた資料をエージェントへ提供する目的を説明している。

## 依存関係

- CLIセットアップを利用する場合、README記載の要件はNode.js 22.13以上。手動MCP接続ではContext7サーバーURLとAPIキーをクライアントに設定する。

## 実行条件

- READMEによると、CLIは `npx ctx7 setup` で設定し、Cursor・Claude・OpenCodeなど特定のエージェントを指定するオプションもある。MCP方式は `https://mcp.context7.com/mcp` をクライアントに登録し、AuthorizationヘッダーでAPIキーを渡す。APIキーは高いレート制限のため推奨とされている。

対応言語: 対応言語はREADMEから不明。README内の多言語リンクはドキュメントの翻訳を示すもので、取得機能の対応言語を確認する根拠とはならない。（出典: https://github.com/upstash/context7）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Node.js 22.13以上の環境で `npx ctx7 setup` を実行し、CLI＋SkillsまたはMCP方式を選択する。質問に `use context7` を添えて利用でき、対象ライブラリが明確なら例のように `use library /supabase/supabase` とIDを指定する。特定バージョンを尋ねる場合はプロンプトにバージョンを記載する。

## 変更履歴

- 2026-12-04: 初回登録
