---
name: "react-swipeable-list"
genre: "other"
url: "https://github.com/marekrozmus/react-swipeable-list"
repo: "marekrozmus/react-swipeable-list"
license: "MIT"
stars: 131
language: "JavaScript"
created: "2021-02-04"
updated: "2024-10-11"
forks: 19
open_issues: 10
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 2322
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 実行条件。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/awe0_io/status/2137043656989114782"]
fetched_at: "2026-12-27T18:57:50.433998+00:00"
---

# react-swipeable-list

## 出来ること

- Reactのリスト項目に左右のスワイプ操作を設定できる。READMEでは、左右に1つ以上のアクションを表示する例、Android・iOS・MSのリスト挙動、スワイプ距離のしきい値やスクロールとの競合を調整するpropsを説明している。

## 目的・背景

- READMEによると、既存のsandstreamdev/react-swipeable-listを基に、表示された領域内のボタンと複数のスワイプ挙動をサポートするため全体を再実装したコンポーネント。

## 依存関係

- READMEにある導入手順はnpmまたはyarnでreact-swipeable-listを追加し、コンポーネントとCSSを読み込む方法。ほかの依存関係はREADME本文から確認できない。

## 実行条件

- Reactコンポーネントとして利用する。READMEにはNode.jsやReactの対応バージョン、対応ブラウザ、OS要件の明記はない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `npm install react-swipeable-list` または `yarn add react-swipeable-list` で導入する。2. READMEの例のように`SwipeableList`、`SwipeableListItem`、`LeadingActions`、`TrailingActions`、`SwipeAction`を読み込み、CSSもimportする。3. `SwipeableListItem`にleadingActionsとtrailingActionsを渡し、`SwipeAction`の`onClick`に処理を設定する。

## 変更履歴

- 2026-12-27: 初回登録
