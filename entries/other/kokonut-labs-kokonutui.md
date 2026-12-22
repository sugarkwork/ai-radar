---
name: "Kokonut UI"
genre: "other"
url: "https://github.com/kokonut-labs/kokonutui"
repo: "kokonut-labs/kokonutui"
license: "MIT"
stars: 2510
language: "TypeScript"
created: "2024-11-01"
updated: "2026-12-21"
forks: 168
open_issues: 2
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 116606
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/awe0_io/status/2122225506993193214"]
fetched_at: "2026-12-21T17:03:27.914388+00:00"
---

# Kokonut UI

## 出来ること

- Tailwind CSS、Motion、shadcn/uiを使った100以上のReactコンポーネントを提供する。READMEにはAI向けのツール呼び出し・承認・モデル選択・音声UI、ボタン、カード、入力、ナビゲーション、メディアなどのカテゴリと例が掲載されている。コンポーネントはプロジェクトのコードベースに追加して利用する。

## 目的・背景

- SaaSやAI製品向けのUIを構成するコンポーネントを提供する。READMEは、エージェントまたはshadcn CLIで導入でき、追加後のコードは利用者が管理すると説明している。

## 依存関係

- READMEでは、コンポーネントはTailwind CSS、Motion、shadcn/uiを使って構築されていると説明されている。各コンポーネントのページに導入されるパッケージが掲載される。

## 実行条件

- READMEの導入手順はshadcn CLIを使う。レジストリを使う場合はcomponents.jsonに名前空間を設定し、コンポーネント名を指定して追加する。個別コンポーネントの追加パッケージは各ドキュメントページで確認する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- レジストリを使う場合、READMEの例に従ってcomponents.jsonのregistriesに `"@kokonutui": "https://kokonutui.com/r/{name}.json"` を追加し、`npx shadcn@latest add @kokonutui/ai-tool-approval` を実行する。追加後は `@/components/kokonutui/ai-tool-approval` から読み込む例が示されている。components.jsonを変更せず、このリポジトリから直接追加する方法として `npx shadcn@latest add kokonut-labs/kokonutui/ai-tool-approval` も掲載されている。

## 変更履歴

- 2026-12-22: 初回登録
