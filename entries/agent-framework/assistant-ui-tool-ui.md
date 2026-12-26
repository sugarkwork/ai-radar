---
name: "Tool UI"
genre: "agent-framework"
url: "https://github.com/assistant-ui/tool-ui"
repo: "assistant-ui/tool-ui"
license: "MIT"
stars: 801
language: "TypeScript"
created: "2025-11-03"
updated: "2026-08-31"
forks: 40
open_issues: 2
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 15220
archived: true
flags: ["unverified"]
risk_notes: "READMEの説明に基づく登録。個々のコンポーネントの実用性・再現性は独立確認していない。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/awe0_io/status/2124065393832845707"]
fetched_at: "2026-12-26T10:33:34.260238+00:00"
---

# Tool UI

## 出来ること

- AIチャットでtool callが返すデータを、選択肢、フォーム、表、チャート、メディアカード、承認UIなどのReactコンポーネントで表示し、ユーザーが操作できる形にする。READMEにはOption List、Question Flow、Geo Map、Weather Widget、Chart、Code Diff、X Post、Approval Cardなどが掲載されている。各コンポーネントにはpayload検証用のZod schemaがあるとREADMEは説明している。

## 目的・背景

- モデルのtool call結果をraw JSONのまま会話に表示する代わりに、内容を把握し操作できるUIに変換するためのコンポーネント集。READMEでは、ユーザーの選択がassistantへ返され、receiptとして保持される構成も説明されている。

## 依存関係

- READMEによるとshadcn/uiの方式でコンポーネントを利用者のコードベースへコピーして使い、Radix primitives、Tailwind stylingを基盤とする。各コンポーネントのpayload schemaにはZodを使用する。

## 実行条件

- READMEが明記するのはReactコンポーネントであることと、shadcn/ui方式でコードベースへコピーして利用すること。必要なReact版、Node.js版、OS、個別の導入条件はREADME本文に記載がない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuick Start（https://tool-ui.com/docs/quick-start）を参照し、利用するコンポーネントをコピーしてReactアプリのコードベースへ追加する。READMEはcopy/paste方式と説明しているが、具体的な導入コマンドや設定手順は添付READMEに含まれていない。

## 変更履歴

- 2026-12-26: 初回登録
