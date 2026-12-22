---
name: "use-gesture"
genre: "3d-motion"
url: "https://github.com/pmndrs/use-gesture"
flags: ["unverified"]
risk_notes: "元投稿の見えている範囲には本リポジトリの説明がなく、21件の一覧との対応は確認できない。READMEのVanilla例はanimeとsetActiveの定義を省略している。"
repo: "pmndrs/use-gesture"
stars: 9637
forks: 340
open_issues: 57
size_kb: 186993
language: "TypeScript"
created: "2018-03-23"
updated: "2024-07-15"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/e1genqq/status/2122081757101223992"]
fetched_at: "2026-12-21T13:41:10.186359+00:00"
---

# use-gesture

## 出来ること

- ドラッグ、マウス移動、ホバー、スクロール、ホイール、ピンチのイベントを処理できる。Reactでは各フックと複数のジェスチャーを扱うuseGestureを利用できる。

## 目的・背景

- マウスやタッチの操作データをコンポーネントやビューに結び付け、ドラッグに追従する要素などを実装する。

## 依存関係

- React向けは@use-gesture/react、Vanilla JavaScript向けは@use-gesture/vanillaを導入する。アニメーションライブラリは任意。READMEのReact例では@react-spring/webを使用する。

## 実行条件

- READMEにnpmまたはYarnでの導入手順がある。タッチ端末でドラッグとブラウザー標準スクロールの干渉を防ぐため、対象要素にtouchActionを設定する。Node.jsやReactの対応バージョンは添付READMEでは不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Reactプロジェクトで `npm install @use-gesture/react` を実行する。`useDrag`をインポートし、コールバックでmovementとdownを受け取る。戻り値のbind()を対象要素に展開し、touchActionを設定する。READMEのアニメーション例では別途`@react-spring/web`を使用する。Vanillaの場合は`npm install @use-gesture/vanilla`を使用する。

## 変更履歴

- 2026-12-22: 初回登録
