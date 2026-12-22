---
name: "CopilotKit"
genre: "agent-framework"
url: "https://github.com/CopilotKit/CopilotKit"
repo: "CopilotKit/CopilotKit"
license: "MIT"
stars: 39364
language: "TypeScript"
created: "2023-06-19"
updated: "2026-12-22"
forks: 4923
open_issues: 479
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 953362
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/awe0_io/status/2122365846563791327"]
fetched_at: "2026-12-22T05:14:45.977183+00:00"
---

# CopilotKit

## 出来ること

- 公式READMEでは、React、Angular、Vue、React Native、Slack、Microsoft Teams向けに、チャット、生成UI、共有状態、human-in-the-loopを提供すると説明されています。エージェントのイベントはAG-UI経由で流れ、UIを描画するツールの呼び出しや、人による承認待ちなどを扱えるとしています。これらはREADMEの機能説明であり、個別環境での動作を独立に検証した結果ではありません。

## 目的・背景

- READMEは、AIエージェントを実際の利用者向け製品に組み込み、エージェントの処理をチャットや生成UIなどの製品体験として提示するためのオープンソーススタックと説明しています。

## 依存関係

- README掲載の手動Next.js例では、`@copilotkit/react-core` と `@copilotkit/runtime` をnpmでインストールし、環境変数 `OPENAI_API_KEY` を設定します。

## 実行条件

- READMEの手動例はNext.jsアプリを対象にし、Copilot RuntimeのAPIルートと、クライアント側の `CopilotKitProvider` および `CopilotSidebar` を設定します。例では `openai:gpt-6-luna` を指定しています。README記載の例であり、実行確認はしていません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例に沿った手順：1. `npm install @copilotkit/react-core @copilotkit/runtime` を実行。2. `.env.local` に `OPENAI_API_KEY=your_openai_api_key` を設定。3. `app/api/copilotkit/[[...slug]]/route.ts` に `CopilotRuntime`、`BuiltInAgent`、`createCopilotRuntimeHandler` を使うAPIルートを作成。4. `app/page.tsx` で `CopilotKitProvider` と `CopilotSidebar` を読み込み、`runtimeUrl="/api/copilotkit"` を指定します。詳しいコードは公式READMEに掲載されています。

## 変更履歴

- 2026-12-22: 初回登録
