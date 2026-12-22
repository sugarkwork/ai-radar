---
name: "react-rewards"
genre: "other"
url: "https://github.com/thedevelobear/react-rewards"
repo: "thedevelobear/react-rewards"
license: "MIT"
stars: 1689
language: "TypeScript"
created: "2018-11-12"
updated: "2026-11-03"
forks: 60
open_issues: 1
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 100
size_kb: 6618
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/awe0_io/status/2135239681390592237"]
fetched_at: "2026-12-22T17:41:30.074200+00:00"
---

# react-rewards

## 出来ること

- Reactアプリに紙吹雪、絵文字、風船、花火、星のポップなどのマイクロインタラクションを追加できる。READMEではWebGL2描画とCanvas 2Dへのフォールバック、フレームレート非依存、動きを抑える設定への配慮を説明している。

## 目的・背景

- ユーザーの操作に対する報酬演出をアプリに加えるライブラリ。演出がアプリに合わない場合は物理設定を調整して控えめにできるとREADMEに記載されている。

## 依存関係

- React 18以降が必要。パッケージはESMのみ。

## 実行条件

- README記載の対応環境はChrome・Edge 87以降、Firefox 79以降、Safari 14.1以降（iOS 14.5以降）。利用可能ならWebGL2、そうでなければCanvas 2Dで描画する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `pnpm add react-rewards`、`npm install react-rewards`、または`yarn add react-rewards`で導入する。Reactコンポーネントで`useRef<HTMLButtonElement>(null)`を作り、`useReward(ref, confetti)`から`reward`を取得する。ボタンにrefを渡し、クリック時に`reward()`を呼び出すと、その要素の中央から演出が始まる。

## 変更履歴

- 2026-12-22: 初回登録
