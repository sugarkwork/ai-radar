---
name: "react-error-boundary"
genre: "other"
url: "https://github.com/bvaughn/react-error-boundary"
repo: "bvaughn/react-error-boundary"
license: "MIT"
stars: 7993
language: "TypeScript"
created: "2017-07-18"
updated: "2026-12-07"
forks: 232
open_issues: 0
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 17
size_kb: 8099
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係・実行条件。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/awe0_io/status/2136684964125241642"]
fetched_at: "2026-12-26T10:11:00.927739+00:00"
---

# react-error-boundary

## 出来ること

- Reactコンポーネントの子孫ツリーでレンダリング中に発生したエラーを捕捉し、fallback UIを表示できます。fallbackから`resetErrorBoundary`を呼び出して再試行する例がREADMEにあります。`useErrorBoundary`フックは、最寄りの境界でエラーを表示またはリセットする用途です。

## 目的・背景

- Reactのエラー境界を再利用可能なコンポーネントとして提供します。READMEによると、サーバーサイドレンダリング、イベントハンドラー、境界自身、レンダリング後に実行される非同期コードのエラーは捕捉しません。イベントや非同期処理のエラーには`useErrorBoundary`を使う方法が案内されています。

## 依存関係

- README本文では依存パッケージのバージョン条件は明記されていません。

## 実行条件

- READMEはReact DOMとReact Nativeを含むReactレンダラーをサポートすると説明しています。ES Modulesをサポートしないフレームワークまたはランタイムでは、ライブラリのversion 5を使うよう案内しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- npm、pnpm、またはyarnで`react-error-boundary`をインストールし、保護したいコンポーネントの周囲を`<ErrorBoundary>`で囲みます。`fallbackRender`などで代替UIを指定し、必要に応じて`resetErrorBoundary`で再試行します。

## 変更履歴

- 2026-12-26: 初回登録
