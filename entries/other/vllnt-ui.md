---
name: "@vllnt/ui"
genre: "other"
url: "https://github.com/vllnt/ui"
repo: "vllnt/ui"
license: "MIT"
stars: 14
language: "TypeScript"
created: "2026-02-09"
updated: "2026-12-21"
forks: 0
open_issues: 66
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 20360
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 元投稿はコンポーネント数を321と述べていますが、同じリポジトリのREADMEは337と記載しています。 元投稿は321コンポーネントと述べていますが、確認したREADMEは337と記載しています。READMEの記載数を採用しました。READMEにあるアクセシビリティやテストの説明はプロジェクトの記述であり、独立検証ではありません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/awe0_io/status/2124018083388174516"]
fetched_at: "2026-12-26T09:36:47.886891+00:00"
---

# @vllnt/ui

## 出来ること

- READMEは、337個のReactコンポーネントを提供すると説明しています。ButtonやInputなどの基本部品のほか、DataTable、AIChatInput、AIMessageBubble、AIToolCallDisplay、ThinkingBlock、金融チャート、Order Book、Status Board、Subscription Cardなどを掲載しています。個別コンポーネントをshadcnレジストリから追加でき、React Native用の別パッケージも案内されています。

## 目的・背景

- 既存のReactプロジェクトで利用できるUIコンポーネント集です。READMEによると、Vercelのui-sdkの挙動を利用し、Tailwind CSSでスタイルを構成しています。

## 依存関係

- READMEの導入例ではpnpmで@vllnt/uiを追加し、Tailwind presetとスタイルシートを読み込みます。shadcn CLIから個別コンポーネントを追加する手順もあります。詳細なセットアップ条件はREADMEが案内するpackages/ui/README.mdとインストールガイドを参照してください。

## 実行条件

- READMEはReact向けWebパッケージと、別パッケージのReact Native rendererを記載しています。Web版の具体的なReactやNode.jsの対応バージョンは、添付READMEには記載がありません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `pnpm add @vllnt/ui`で追加します。
2. アプリのエントリーポイントで`import "@vllnt/ui/styles.css";`を読み込みます。
3. コンポーネントをimportして使用します。READMEの例では`import { Button, Card, Badge } from "@vllnt/ui";`として、JSX内に配置しています。
4. Tailwind 3で独自の`content`を指定する場合は、READMEの例に従い`...uiPreset.content`も含めます。

## 変更履歴

- 2026-12-26: 初回登録
