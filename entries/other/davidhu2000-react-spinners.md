---
name: "react-spinners"
genre: "other"
url: "https://github.com/davidhu2000/react-spinners"
flags: ["unverified"]
risk_notes: "READMEにはReactの対応バージョン、必要な実行環境、peer dependenciesの記載がなく、条件は確認できない。"
repo: "davidhu2000/react-spinners"
stars: 3359
forks: 283
open_issues: 17
size_kb: 18591
language: "TypeScript"
created: "2017-07-05"
updated: "2026-12-21"
archived: false
license: "MIT"
commits_30d: 13
commits_90d: 33
commit_cadence: "weekly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/awe0_io/status/2134937735714730399"]
fetched_at: "2026-12-22T19:58:01.035918+00:00"
---

# react-spinners

## 出来ること

- React向けのローディングスピナーを提供する。READMEの例ではClipLoaderにcolor、loading、cssOverride、sizeなどのpropsを指定でき、loadingがfalseの場合は描画されないと説明されている。

## 目的・背景

- ページの読み込み中表示に使えるスピナーのコレクション。READMEはHalogenを基にしたReact.js用パッケージと説明している。

## 依存関係

- READMEにはYarnで`yarn add react-spinners`、npmで`npm install --save react-spinners`とある。Reactの必要バージョンやpeer dependenciesはREADMEに記載されていない。

## 実行条件

- Reactアプリで利用する例がREADMEに掲載されている。Reactの対応バージョン、Node.jsなどの実行環境条件はREADMEから確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `npm install --save react-spinners`（または`yarn add react-spinners`）で追加する。2. `import { ClipLoader } from "react-spinners"`で読み込む。3. JSXに`<ClipLoader loading={true} />`のように配置し、必要に応じてcolor、size、cssOverrideなどのpropsを指定する。

## 変更履歴

- 2026-12-22: 初回登録
