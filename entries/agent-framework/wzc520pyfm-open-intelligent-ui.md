---
name: "Open Intelligent UI"
genre: "agent-framework"
url: "https://github.com/wzc520pyfm/open-intelligent-ui"
repo: "wzc520pyfm/open-intelligent-ui"
license: "MIT"
stars: 773
language: "TypeScript"
created: "2026-11-22"
updated: "2026-12-21"
forks: 1
open_issues: 2
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 5262
archived: false
flags: []
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/TheArthiAI/status/2134317866413412775"]
fetched_at: "2026-12-21T18:02:50.566667+00:00"
---

# Open Intelligent UI

## 出来ること

- モデルがIUI形式のマークアップを書き、レンダラーがストリームからインターフェースを描画します。READMEでは、UI SDKのウィジェット動作を利用しつつ、レイアウトやSVG、CSSでモデルが画面形状を決める構成と説明しています。ツールを接続すると、`<query>`で読み取り、`call()`で書き込みを行えるとしています。これらはREADMEの説明であり、独立した実機検証結果ではありません。

## 目的・背景

- READMEによると、既定コンポーネントのカタログから選ぶ方式ではなく、UI SDKから動作を利用し、モデルが画面の形状を決めることを目指しています。DESIGN.mdのトークンをCSS変数に変換し、記述上のガイダンスをシステムプロンプトに含める構成です。

## 依存関係

- README記載の手動導入コマンドは `npm install @open-intelligent-ui/react @open-intelligent-ui/core @ui-sdk/react @ui-sdk/core` です。React以外にVue、Svelte、Solid、フレームワークなし向けのパッケージも案内されています。

## 実行条件

- READMEはNode 22以上とpnpmを前提に、`pnpm install`、`pnpm dev`で試す手順を示しています。統合用のReact例ではReact 19以降のパッケージが案内されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ローカルで試すには、リポジトリのREADMEに従いNode 22以上とpnpmを用意して `pnpm install`、`pnpm dev` を実行します。Vite + Reactアプリの雛形を作る手順として `npm create open-intelligent-ui@latest my-app`、続けて `cd my-app && npm install && npm run dev` も記載されています。

## 変更履歴

- 2026-12-22: 初回登録
