---
name: "Tahoe UI"
genre: "agent-framework"
url: "https://github.com/bravohenry/tahoeui"
repo: "bravohenry/tahoeui"
license: "MIT"
stars: 142
language: "TypeScript"
created: "2026-12-26"
updated: "2026-12-28"
forks: 8
open_issues: 2
commits_30d: 5
commit_cadence: "weekly"
commits_90d: 5
size_kb: 2030
archived: false
flags: ["unverified"]
risk_notes: "READMEで確認できた動作条件はReact 19、Tailwind CSS 4、Node.js 20.11以上です。エージェント連携には別途アプリ側の実装が必要で、コンポーネントを導入しただけではモデルに接続されません。"
type: "repo"
added: "2026-12-30"
first_seen: "2026-12-30"
sources: ["https://x.com/CY160909/status/2138132974944055502"]
fetched_at: "2026-12-30T06:30:58.810303+00:00"
---

# Tahoe UI

## 出来ること

- 人とエージェントが同じReactインターフェースのコントロールを操作するためのUIコンポーネントを提供します。READMEは26コンポーネントを案内し、タブの選択状態を人の操作とエージェントのアクションで共通のsetterに接続する例を掲載しています。UI SDKはエージェントが画面上の同じコントロールを操作するためのもの、AI SDKはメッセージとツール呼び出しをモデルにつなぐものと説明されています。コンポーネント単体ではモデル接続は行いません。

## 目的・背景

- 人が画面を直接操作してエージェントの作業を調整し、その状態をエージェント側と共有できるインターフェースを目指すとREADMEで説明されています。デモはサンプルデータと定型応答を使用し、オンライン専用でテンプレートはインストールできません。

## 依存関係

- README記載の前提はReact 19、Tailwind CSS 4、Node.js 20.11以上です。CLIが依存関係をインストールし、編集可能なソースをアプリにコピーします。

## 実行条件

- READMEでは `npx tahoeui init` で初期化し、`npx tahoeui add tabs` のように必要なコンポーネントを追加する手順を案内しています。Next.jsではグローバルスタイルの後にテーマCSSを読み込み、`TahoeProvider` でアプリを囲む例があります。インストール後の編集ファイルを `npx tahoeui@latest update` すると上書きされるため、READMEは更新前のバックアップを案内しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. React 19、Tailwind CSS 4、Node.js 20.11以上のアプリで `npx tahoeui init` を実行します。2. `npx tahoeui list` でコンポーネントを確認し、`npx tahoeui add <name>` で追加します。3. READMEの例に従って `TahoeProvider` とテーマを設定します。エージェントと人の操作で同じ状態を共有する場合は、UIの `onChange` とエージェントのアクションを同一のsetterにつなぎます。

## 変更履歴

- 2026-12-30: 初回登録
