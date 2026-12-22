---
name: "React CountUp"
genre: "link-asset"
url: "https://github.com/glennreyes/react-countup"
repo: "glennreyes/react-countup"
license: "MIT"
stars: 2066
language: "JavaScript"
created: "2016-05-07"
updated: "2026-12-22"
forks: 137
open_issues: 32
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 1
size_kb: 6023
archived: true
flags: ["unverified"]
risk_notes: "READMEの警告によると、React CountUpは非推奨で、修正・リリースはなく、リポジトリはアーカイブ済み。Vite 8かつ package.json で type=module を設定した環境では v6.5.3 が Element type is invalid となる場合があり、READMEは v6.5.2 を案内している。投稿の「8個のオープンソースライブラリ」への掲載対象URLとの対応以外に、投稿者による個別の評価や実用性は未確認。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/awe0_io/status/2135324772015947954"]
fetched_at: "2026-12-22T17:30:32.235717+00:00"
---

# React CountUp

## 出来ること

- Reactコンポーネントまたはフックで数値のカウントアップ遷移を表示できる。開始値・終了値・時間・小数桁・区切り文字・接頭辞・接尾辞を設定でき、render propによる手動開始や遅延開始も可能。READMEには、基本例として `<CountUp end={100} />`、render propで `start` を呼ぶ例、`useCountUp` フックの例が掲載されている。

## 目的・背景

- CountUp.jsを包む設定可能なReactコンポーネントとして説明されている。公式READMEは本パッケージをdeprecatedとし、修正・リリースを行わずリポジトリをアーカイブしたと案内している。

## 依存関係

- READMEはCountUp.jsをラップするパッケージと説明している。その他の依存関係は、提供されたREADME本文では確認できない。

## 実行条件

- React向けパッケージ。READMEには `yarn add react-countup` の導入例がある。Vite 8で package.json の `type` が `module` の場合、READMEによれば v6.5.3 で `Element type is invalid` が起きることがあり、v6.5.2を使用する案内がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順: `yarn add react-countup` を実行し、コードで `import CountUp from 'react-countup';` と読み込む。`<CountUp end={100} />` を描画すると、初期値0から100へのカウントアップ遷移を開始する。

## 変更履歴

- 2026-12-22: 初回登録
