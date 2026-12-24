---
name: "MCPJam Inspector"
genre: "mcp-server"
url: "https://github.com/MCPJam/inspector"
repo: "MCPJam/inspector"
license: "unknown"
stars: 2397
language: "TypeScript"
created: "2025-05-23"
updated: "2026-12-24"
forks: 335
open_issues: 585
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 472727
archived: false
flags: ["unverified"]
risk_notes: "GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/hsianghui/status/2133800872031498449"]
fetched_at: "2026-12-24T09:17:21.835471+00:00"
---

# MCPJam Inspector

## 出来ること

- MCPサーバーのtools、resources、resource templates、prompts、elicitation flowsを手動実行し、JSON-RPCログを確認できる。PlaygroundではLLMを使ったサーバー操作、Chat/Trace/Raw表示、OpenAI Apps SDKとMCP app UIの検査に対応するとREADMEに記載。evalでは期待するtool callsを設定して複数LLMで実行し、accuracyを追跡できる。CLI/SDK、CIでのconformance・E2E・eval実行も案内されている。

## 目的・背景

- READMEは、ChatGPT、Claude、Cursorなどのクライアントごとのサーバー解釈の違いを検査し、連携の問題や回帰を見つける用途を挙げている。18 client configurations、170+ modelsという対応規模はREADMEの説明であり、独立検証値ではない。

## 依存関係

- ローカルのターミナル版はNode.js 20+が必要。READMEのQuick startは `npx @mcpjam/inspector@latest`。ホスト版とデスクトップ版にはローカルランタイム要件がないとREADMEに記載。

## 実行条件

- ホスト版はHTTPSサーバーURLのみ対応し、STDIO、トンネリング、skills、tasksにはローカルInspectorが必要。ターミナル版とデスクトップ版はHTTP/SとローカルSTDIOに対応。デスクトップ版はMacとWindows向けとREADMEに記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ローカルで起動する場合はNode.js 20+を用意して `npx @mcpjam/inspector@latest` を実行する。インストール不要で試す場合はREADME記載のHosted appを開く。

## 変更履歴

- 2026-12-24: 初回登録
