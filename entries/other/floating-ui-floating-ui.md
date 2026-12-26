---
name: "Floating UI"
genre: "other"
url: "https://github.com/floating-ui/floating-ui"
repo: "floating-ui/floating-ui"
license: "MIT"
stars: 33098
language: "TypeScript"
created: "2016-03-29"
updated: "2026-12-18"
forks: 1785
open_issues: 59
commits_30d: 12
commit_cadence: "weekly"
commits_90d: 27
size_kb: 42208
archived: false
flags: ["unverified"]
risk_notes: "投稿に列挙された10種類のコンポーネントがこのリポジトリで個別に提供されるかは、添付READMEから確認できない。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/awe0_io/status/2135953856253284813"]
fetched_at: "2026-12-26T00:18:22.313716+00:00"
---

# Floating UI

## 出来ること

- ツールチップ、ポップオーバー、ドロップダウンなどのフローティング要素を、別の要素にアンカーして配置するためのライブラリ。画面端での衝突を避ける配置機能があり、React向けにはアクセシブルな操作を組み合わせるためのフックとコンポーネントも提供するとREADMEに記載されている。

## 目的・背景

- スクロールコンテナなどを含むレイアウトで、フローティング要素を基準要素のそばに保ち、画面端で隠れないようにする際の課題に対応する。操作を伴うUIでのアクセシビリティ上の課題にも使える低レベル機能を提供するとREADMEは説明している。

## 依存関係

- READMEの導入例では、利用環境に応じて npm パッケージを選択する。Vanilla JavaScript向けは @floating-ui/dom、React DOM向けは @floating-ui/react または @floating-ui/react-dom、React Native向けは @floating-ui/react-native、Vue向けは @floating-ui/vue。独自プラットフォーム向けには @floating-ui/core を案内している。

## 実行条件

- READMEはVanilla JavaScriptのWeb、React DOM、React Native、Vueでの利用を案内している。Canvas/WebGLなどJavaScriptを実行できる他の環境では、Platformを独自に作成して利用できるとしている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Vanilla JavaScriptのWebでは `npm install @floating-ui/dom` を実行する。React DOMで配置と操作支援を使う場合は `npm install @floating-ui/react`、配置のみの場合は `npm install @floating-ui/react-dom`。READMEは基本的なツールチップを作るチュートリアルも案内している。

## 変更履歴

- 2026-12-26: 初回登録
