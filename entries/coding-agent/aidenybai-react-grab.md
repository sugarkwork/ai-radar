---
name: "React Grab"
genre: "coding-agent"
url: "https://github.com/aidenybai/react-grab"
repo: "aidenybai/react-grab"
flags: ["unverified"]
risk_notes: "READMEはReact Grab利用時にエージェントが「2× faster」と主張していますが、比較条件や測定方法は添付READMEから確認できません。README記載の導入・機能は独立実測していません。"
stars: 7793
forks: 344
open_issues: 159
size_kb: 89221
language: "TypeScript"
created: "2025-10-17"
updated: "2026-12-11"
archived: false
license: "MIT"
commits_30d: 1
commits_90d: 2
commit_cadence: "monthly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/awe0_io/status/2122623645319397574"]
fetched_at: "2026-12-22T20:14:56.723789+00:00"
---

# React Grab

## 出来ること

- READMEによると、ブラウザー上でUI要素にカーソルを合わせて⌘CまたはCtrl+Cを押すと、選択要素とコンポーネントスタック、ソース位置を含むコンテキストをコピーできます。READMEは、これをエージェントに貼り付けて使う方法を案内しています。

## 目的・背景

- READMEは、エージェントが選択箇所の実際のソースを特定できるようにするツールと説明しています。READMEにはエージェントが「2× faster」となるとの記述もありますが、測定条件は確認できていません。

## 依存関係

- 手動導入例では、Next.jsのApp routerまたはPages router、Vite、Webpackを対象にしています。Webpackの例は`npm install react-grab`を案内し、Viteの例は`react-grab`を動的importします。Next.jsの例は開発時にunpkg.comからスクリプトを読み込みます。

## 実行条件

- READMEの例ではReactアプリに導入し、Next.js・Vite・Webpackそれぞれのエントリーポイント等に設定します。提示された各例では開発環境に限定して読み込む条件が記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- プロジェクトのルートで`npx grab@latest init`を実行します。README記載の操作手順は、アプリ内のUI要素にカーソルを合わせ、⌘CまたはCtrl+Cを押し、コピーされたコンテキストをエージェントに貼り付ける、というものです。

## 変更履歴

- 2026-12-22: 初回登録
