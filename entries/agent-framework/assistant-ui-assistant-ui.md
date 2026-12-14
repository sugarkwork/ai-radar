---
name: "assistant-ui"
genre: "agent-framework"
url: "https://github.com/assistant-ui/assistant-ui"
repo: "assistant-ui/assistant-ui"
license: "MIT"
stars: 13640
language: "TypeScript"
created: "2023-11-22"
updated: "2026-12-14"
forks: 1402
open_issues: 17
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 286274
archived: false
flags: []
type: "repo"
added: "2026-12-14"
first_seen: "2026-12-14"
risk_notes: ""
sources: ["https://x.com/awe0_io/status/2121531136224727396"]
fetched_at: "2026-12-14T12:34:22.532168+00:00"
---

# assistant-ui

## 出来ること

- READMEによると、Reactアプリ向けにチャット画面を構成するTypeScriptライブラリ。ストリーミング、添付、Markdown、コードハイライト、音声入力、キーボード操作、アクセシビリティを備えると説明されている。ツール呼び出しやJSONのReactコンポーネント表示、ユーザー承認UIにも対応すると記載。

## 目的・背景

- READMEは、チャットUIをThread、Message、Composerなどの部品から構成し、スタイルをカスタマイズできるライブラリとして紹介している。

## 依存関係

- READMEの直接インストール例は `npm install @assistant-ui/react @assistant-ui/ai-sdk ai`。CLIはNext.jsアプリの作成、または既存プロジェクトへのスタイル付きコンポーネント追加に使えると記載。

## 実行条件

- READMEの利用例はReact/TypeScriptで、`AssistantRuntimeProvider`、`useChatRuntime`、`Thread`を使う。`useChatRuntime`はVercel AI SDKに接続し、LangGraph、Data Stream、独自ランタイムへの差し替えも可能と説明されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のCLI手順は、新規作成が `npx assistant-ui@latest create`、既存プロジェクトへの追加が `npx assistant-ui@latest init`。パッケージを直接導入する場合は `npm install @assistant-ui/react @assistant-ui/ai-sdk ai`。

## 変更履歴

- 2026-12-14: 初回登録
