---
name: "react-colorful"
genre: "other"
url: "https://github.com/omgovich/react-colorful"
repo: "omgovich/react-colorful"
stars: 3576
forks: 128
open_issues: 11
size_kb: 3042
language: "JavaScript"
created: "2020-07-23"
updated: "2026-12-23"
archived: false
license: "MIT"
commits_30d: 19
commits_90d: 29
commit_cadence: "weekly"
flags: []
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
risk_notes: ""
sources: ["https://x.com/AKhomssi/status/2136304677390102710"]
fetched_at: "2026-12-25T04:46:31.548587+00:00"
---

# react-colorful

## 出来ること

- React・Preactアプリにカラーピッカーを組み込める。HEX、RGB、HSL、HSV、OKLCH、OKLabとアルファ値付き形式に対応。onChangeは色の変更ごと、onChangeEndは操作終了時に呼ばれる。HexColorInputで直接入力欄も追加できる。

## 目的・背景

- 色選択UIの再実装を減らすためのコンポーネント。READMEによると、使用する部分のツリーシェイキング、タッチ操作、WAI-ARIAに沿ったアクセシビリティをサポートする。

## 依存関係

- READMEは依存関係なしと記載。ReactまたはPreactアプリ向けで、Preact利用時の項目もある。依存関係の厳密な区分や対応バージョンは添付範囲では不明。

## 実行条件

- React・Preactアプリで使用する。OKLCH・OKLabピッカーには新しいブラウザーが必要とされる。具体的な最低ブラウザーバージョンは添付範囲では不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- npm install react-colorful を実行。HexColorPickerをreact-colorfulからimportし、useStateで色を保持する。colorに現在値、onChangeに更新関数を渡す。入力欄が必要ならHexColorInputにも同じ値と更新関数を渡す。

## 変更履歴

- 2026-12-25: 初回登録
