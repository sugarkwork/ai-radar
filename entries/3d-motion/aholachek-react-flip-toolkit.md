---
name: "React FLIP Toolkit"
genre: "3d-motion"
url: "https://github.com/aholachek/react-flip-toolkit"
flags: ["unverified"]
risk_notes: "READMEの機能説明に基づく。対象Reactバージョンや詳細な実行環境は添付範囲では不明。"
repo: "aholachek/react-flip-toolkit"
stars: 4184
forks: 139
open_issues: 59
size_kb: 169929
language: "TypeScript"
created: "2018-06-14"
updated: "2024-09-28"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/e1genqq/status/2122081757101223992"]
fetched_at: "2026-12-21T13:38:46.327889+00:00"
---

# React FLIP Toolkit

## 出来ること

- READMEでは要素の位置・拡大縮小・不透明度のアニメーション、共有要素の遷移、スプリングによる順次アニメーションを紹介している。親の拡縮で子が歪むのを抑える機能も比較表に記載されている。

## 目的・背景

- FLIP方式でレンダリング間の要素の変化をアニメーション化する。異なる表示間でも同じflipIdで要素を対応付けられる。機能はREADMEの説明に基づく。

## 依存関係

- React向けの使用例では react-flip-toolkit から Flipper と Flipped を読み込む。リストのシャッフル例は追加で lodash.shuffle を使用する。

## 実行条件

- npmまたはYarnで導入する。FlipperのflipKeyをアニメーションの契機となる値に設定し、FlippedのflipIdをレンダリング間で一致させる。OSやReactの対応バージョンは添付範囲では不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `npm install react-flip-toolkit` または `yarn add react-flip-toolkit` を実行する。
2. 対象要素を `<Flipper flipKey={state}>` で囲む。
3. 動かす要素を `<Flipped flipId="square">` で囲む。
4. stateを変更して遷移を発生させる。必要に応じて `spring="wobbly"` や `stagger` を指定する。

## 変更履歴

- 2026-12-22: 初回登録
