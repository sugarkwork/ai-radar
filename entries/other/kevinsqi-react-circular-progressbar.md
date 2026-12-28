---
name: "React Circular Progressbar"
genre: "other"
url: "https://github.com/kevinsqi/react-circular-progressbar"
repo: "kevinsqi/react-circular-progressbar"
license: "MIT"
stars: 1119
language: "TypeScript"
created: "2016-05-29"
updated: "2025-02-23"
forks: 128
open_issues: 40
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 3697
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/awe0_io/status/2137504941988253702"]
fetched_at: "2026-12-28T17:14:23.146724+00:00"
---

# React Circular Progressbar

## 出来ること

- SVGで円形プログレスバーを表示するReactコンポーネント。最小値・最大値、表示テキスト、線幅、背景、時計回り／反時計回り、円弧の割合、各SVG要素のスタイルを設定できる。READMEには`buildStyles`を使った色・回転・線端・文字サイズ・遷移時間の設定例も掲載されている。投稿者は画像編集UIの書き出し進捗表示用部品として紹介している。

## 目的・背景

- 投稿者は、10個のオープンソース部品を組み合わせたオンライン画像編集UIの部品一覧として本リポジトリを挙げ、「書き出し進捗」の用途を示している。

## 依存関係

- READMEではnpmまたはYarnでインストールし、Reactコードからコンポーネントをimportする手順が示されている。CSSをimportする場合はCSS loaderが必要で、loaderがない場合はスタイルファイルをプロジェクトにコピーする方法が案内されている。

## 実行条件

- README記載の利用方法はReactプロジェクトでのコンポーネント利用。CSS importにはCSS loaderが必要（create-react-appでは設定済みと説明）。対応React版や追加の実行環境条件は、添付READMEの確認範囲では記載を確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `yarn add react-circular-progressbar`または`npm install --save react-circular-progressbar`で追加し、`CircularProgressbar`と`react-circular-progressbar/dist/styles.css`をimportする。`<CircularProgressbar value={66} text="66%" />`のように利用できる。範囲を変更する場合は`minValue`と`maxValue`を指定する。

## 変更履歴

- 2026-12-28: 初回登録
