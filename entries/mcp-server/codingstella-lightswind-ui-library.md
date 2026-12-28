---
name: "Lightswind UI"
genre: "mcp-server"
url: "https://github.com/codingstella/Lightswind-UI-Library"
repo: "codingstella/Lightswind-UI-Library"
license: "MIT"
stars: 1304
language: "TypeScript"
created: "2023-07-11"
updated: "2026-12-27"
forks: 130
open_issues: 0
commits_30d: 9
commit_cadence: "weekly"
commits_90d: 9
size_kb: 265998
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿文は掲載ツールを「all free」とまとめていますが、READMEには無料コンポーネントに加えてProコンポーネント、Proブロック、テンプレートが記載されています。投稿内で本リポジトリを指している場合、すべての提供物が無料という解釈とは一致しません。 READMEでは無料コンポーネントのほか、Proコンポーネント、Proブロック、テンプレートも案内されています。投稿文の「all free」が本リポジトリにも当てはまるかは確認できず、有料コンテンツの利用条件は別途確認が必要です。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/0xclayo/status/2131052747021566146"]
fetched_at: "2026-12-28T10:20:22.041397+00:00"
---

# Lightswind UI

## 出来ること

- ReactとTailwind CSS向けのアニメーション付きコンポーネント、ブロック、テンプレートをソースコードとして導入できます。READMEでは、MCPサーバー経由でAIコーディングエージェントからコンポーネントの検索・ドキュメント閲覧・導入ができると説明されています。

## 目的・背景

- コンポーネントを利用者のプロジェクト内に配置し、コードを所有・変更できるライブラリとして紹介されています。3D/WebGLエフェクトやアニメーションを含むUI素材を提供するとREADMEに記載されています。

## 依存関係

- READMEの要件はNode.js 18以上、React 18または19、Tailwind CSS v3またはv4です。Next.js（AppまたはPages Router）またはViteのプロジェクトが対象とされています。

## 実行条件

- READMEに記載された基本導入手順は、プロジェクトルートで `npx lightswind@latest init` を実行し、続けて `npx lightswind@latest add <component-name>` でコンポーネントを追加する方法です。Proコンテンツの導入にはライセンスキーが必要と記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. 要件を満たすNext.jsまたはViteプロジェクトを用意します。2. プロジェクトルートで `npx lightswind@latest init` を実行します。3. `npx lightswind@latest add globe` のようにコンポーネントを追加します。4. READMEの例に従い、ローカルの `components/lightswind/` 配下からimportします。

## 変更履歴

- 2026-12-28: 初回登録
