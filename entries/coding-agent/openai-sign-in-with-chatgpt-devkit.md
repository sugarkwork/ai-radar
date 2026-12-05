---
name: "Sign in with ChatGPT DevKit"
genre: "coding-agent"
url: "https://github.com/openai/sign-in-with-chatgpt-devkit"
repo: "openai/sign-in-with-chatgpt-devkit"
license: "unknown"
stars: 390
language: "TypeScript"
created: "2026-09-29"
updated: "2026-10-07"
forks: 26
open_issues: 6
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 9
size_kb: 365
archived: false
flags: ["unverified"]
risk_notes: "OpenAI作成のコードと文書は非商用ライセンス。第三者のフォントや依存関係には各ライセンスが適用される。Paste PerfectはmacOS 14以降向けで、貼り付け先アプリとの互換性は異なる。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/N1n3VASthR33H/status/2124371240244871664"]
fetched_at: "2026-11-23T12:35:21.133793+00:00"
---

# Sign in with ChatGPT DevKit

> 出典の確認日時: 2026-11-23 12:34 UTC ～ 2026-11-23 12:35 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- `@siwc/local`でローカルNode.jsプロセス上のサインイン、認証情報保存、アカウントプロフィール、モデル検出、Responsesのストリーミングを利用できる。`@siwc/react`はサインイン、接続状態、ChatGPTプラン利用状況を表示するReactコンポーネントを提供する。macOS向けサンプルアプリPaste Perfectは、コピーしたテキストを変換して別アプリへ貼り付ける。

## 目的・背景

- 利用者自身のマシンで動くオープンソースアプリに、ChatGPTアカウントでのサインインと、対象利用者が許可した場合のChatGPTプランを使うAI機能を組み込むための開発キット。

## 依存関係

- README記載のPaste Perfect実行要件はNode.js 22.12以降、Xcode Command Line Tools。Reactコンポーネント利用時は`@siwc/react/styles.css`を一度読み込む。

## 実行条件

- Paste Perfectの実行にはmacOS 14以降が必要。ネイティブ貼り付けを有効にして補助機能アクセスを許可し、編集可能な入力欄にフォーカスして⌘⇧Spaceを押し、8秒以内に右クリックする。貼り付け先アプリとの互換性は異なる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順: `git clone https://github.com/openai/sign-in-with-chatgpt-devkit.git`、`cd sign-in-with-chatgpt-devkit`、`npm ci`、`npm run build`、`npm start`。ダッシュボードでChatGPTにサインインし、ネイティブ貼り付けを有効化して補助機能アクセスを許可する。

## 変更履歴

- 2026-12-05: 初回登録
