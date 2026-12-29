---
name: "React-Motion"
genre: "other"
url: "https://github.com/chenglou/react-motion"
repo: "chenglou/react-motion"
stars: 21914
forks: 1143
open_issues: 192
size_kb: 5349
language: "JavaScript"
created: "2015-06-11"
updated: "2024-01-05"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
flags: []
type: "repo"
added: "2026-12-29"
first_seen: "2026-12-29"
risk_notes: ""
sources: ["https://x.com/RealMarvelX/status/2130687026361967029"]
fetched_at: "2026-12-28T23:51:31.080734+00:00"
---

# React-Motion

## 出来ること

- Reactの要素や値をばね設定でアニメーションできます。複数要素の連動アニメーションや、要素のマウント・アンマウント時の遷移を扱うAPIもあります。

## 目的・背景

- 作者は、ばねのstiffnessとdampingを設定することで、固定のイージング曲線や時間指定を使わずにUI要素を動かす用途を説明しています。割り込み時の挙動を扱いやすくするという効果もREADMEに記されていますが、これは作者の説明です。

## 依存関係

- npmで使う場合、READMEの導入手順は `npm install --save react-motion` です。

## 実行条件

- READMEはReact Native v0.18以降で動作すると記載しています。開発用デモの起動には `npm install` 後に `npm start`、本番版のデモ生成には `npm run build-demos` を案内しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `import {Motion, spring} from 'react-motion'` として読み込み、`<Motion defaultStyle={{x: 0}} style={{x: spring(10)}}>` のように初期値とばねの目標値を指定します。children関数に渡される補間済みの値をReact要素へ適用します。

## 変更履歴

- 2026-12-29: 初回登録
