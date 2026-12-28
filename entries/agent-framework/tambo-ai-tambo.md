---
name: "Tambo"
genre: "agent-framework"
url: "https://github.com/tambo-ai/tambo"
repo: "tambo-ai/tambo"
license: "MIT"
stars: 11228
language: "TypeScript"
created: "2024-06-15"
updated: "2026-12-22"
forks: 572
open_issues: 0
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 9
size_kb: 297208
archived: true
flags: ["unverified"]
risk_notes: "リポジトリはアーカイブ済み。Tambo Cloudは2026-10-31に終了し、READMEはセルフホストを案内している。READMEにはセルフホストの具体的な要件が含まれていないため、実行条件や依存関係の詳細は未確認。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/0xclayo/status/2131052747021566146"]
fetched_at: "2026-12-28T10:19:04.670029+00:00"
---

# Tambo

## 出来ること

- ReactコンポーネントをZodスキーマとともに登録し、エージェントが適切なコンポーネントを選んでpropsをストリーミングし、画面に描画する生成UIを構築できる。ユーザーの入力に応じて一度描画するコンポーネントと、ユーザーが修正を重ねられる状態保持型コンポーネントを扱う。MCPサーバーやブラウザー内で動くローカルツールの接続にも対応するとREADMEに記載されている。

## 目的・背景

- ユーザーに合わせて変化するソフトウェアを作るための、React向け生成UIツールキット。READMEでは、React SDKと会話状態・エージェント実行を担うバックエンドを含むフルスタック構成として説明されている。

## 依存関係

- READMEの導入例はnpmを使い、`npm create tambo-app`で雛形を作成して`npm run dev`で起動する。エージェント用LLMはOpenAI、Anthropic、Gemini、Mistral、またはOpenAI互換プロバイダーのAPIキーを持ち込む構成と記載。セルフホストではDockerを使うとされるが、READMEに詳しい依存バージョンやセルフホスト要件は示されていない。

## 実行条件

- Reactアプリ向け。READMEの最短導入例はnpmコマンドを示す。Tambo Cloudは2026-10-31に終了したため、現在の利用先としてREADMEが案内するのは自身のインフラでのセルフホスト。OSや必要なランタイムの具体的なバージョンはREADME本文から確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では`npm create tambo-app my-tambo-app`を実行し、生成されたディレクトリへ移動して`npm run dev`を実行する。アプリでは`TamboProvider`にコンポーネントを渡し、コンポーネント名・説明・Zod propsスキーマを登録する。セルフホストの詳細はREADMEから`SELF-HOSTING.md`を参照する。

## 変更履歴

- 2026-12-28: 初回登録
