---
name: "React Loading Skeleton"
genre: "other"
url: "https://github.com/dvtng/react-loading-skeleton"
repo: "dvtng/react-loading-skeleton"
license: "MIT"
stars: 4218
language: "TypeScript"
created: "2017-06-20"
updated: "2026-03-05"
forks: 163
open_issues: 7
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 4641
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/awe0_io/status/2134937735714730399"]
fetched_at: "2026-12-22T19:58:19.583298+00:00"
---

# React Loading Skeleton

## 出来ること

- Reactコンポーネント内にローディング状態のスケルトンを表示できます。`Skeleton`は既定で1行、`count`で行数を指定でき、`SkeletonTheme`または各コンポーネントのpropsで色、幅、高さ、角丸、アニメーション時間、方向などを設定できます。READMEでは、読み込み中のコンテンツの位置にスケルトンを置き、既存のスタイルに合わせて表示する設計を説明しています。

## 目的・背景

- 読み込み専用の画面を別に作る代わりに、各コンポーネントにローディング状態を組み込み、レイアウトやタイポグラフィの変更に追従させるという方針です。これはREADMEに記載された設計意図です。

## 依存関係

- READMEの抜粋では、個別の依存パッケージやバージョン条件は確認できません。

## 実行条件

- READMEに示された導入方法は`yarn add react-loading-skeleton`または`npm install react-loading-skeleton`です。例ではReact/TSXから`Skeleton`を読み込み、`react-loading-skeleton/dist/skeleton.css`もimportします。対応するReact・Node.jsのバージョンやOS条件は、確認できたREADME抜粋に記載がありません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `yarn add react-loading-skeleton`または`npm install react-loading-skeleton`で導入します。
2. コンポーネントで`Skeleton`と`react-loading-skeleton/dist/skeleton.css`をimportします。
3. 読み込み中の箇所に`<Skeleton />`を置きます。複数行なら`<Skeleton count={5} />`のように`count`を指定します。
4. 色などをまとめて設定する場合は`SkeletonTheme`で囲み、`baseColor`や`highlightColor`を指定します。

## 変更履歴

- 2026-12-22: 初回登録
