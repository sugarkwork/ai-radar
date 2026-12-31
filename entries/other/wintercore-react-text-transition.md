---
name: "react-text-transition"
genre: "other"
url: "https://github.com/WinterCore/react-text-transition"
repo: "WinterCore/react-text-transition"
license: "MIT"
stars: 638
language: "TypeScript"
created: "2018-04-22"
updated: "2026-05-19"
forks: 27
open_issues: 23
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 1496
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・依存関係。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/awe0_io/status/2138540059800547777"]
fetched_at: "2026-12-31T20:53:03.340255+00:00"
---

# react-text-transition

## 出来ること

- Reactコンポーネント内のテキスト変更をアニメーション表示する。READMEには遷移方向、表示遅延、spring設定、inline表示、CSS classとstyleを指定するpropsが記載されている。

## 目的・背景

- Webページ上でテキストが変わる際にアニメーションを加えるためのReactライブラリ。

## 依存関係

- READMEではReact 16.8以降が必要とされている。spring設定はreact-springの設定として説明されている。

## 実行条件

- npmでパッケージを導入する。READMEのデモ起動手順は `npm run dev`。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `npm install -S react-text-transition` で導入し、`TextTransition` をimportして変更対象のReact nodeをchildrenに渡す。README例ではstateのindexを3秒ごとに更新し、`springConfig={presets.wobbly}` を指定している。

## 変更履歴

- 2026-12-31: 初回登録
