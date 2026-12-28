---
name: "react-easy-crop"
genre: "other"
url: "https://github.com/ValentinH/react-easy-crop"
repo: "ValentinH/react-easy-crop"
license: "MIT"
stars: 2802
language: "TypeScript"
created: "2018-06-18"
updated: "2026-12-23"
forks: 184
open_issues: 8
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 7
size_kb: 9773
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/awe0_io/status/2137504941988253702"]
fetched_at: "2026-12-28T17:12:49.992072+00:00"
---

# react-easy-crop

## 出来ること

- 画像またはHTML5対応動画のクロップUIをReactアプリに追加できる。ドラッグ、ズーム、回転に対応し、クロップ領域の寸法をピクセル値または割合で取得できる。READMEは画像形式についてJPEG、PNG、GIFを例示している。

## 目的・背景

- 投稿者は画像編集画面を構成するオープンソース部品の一つとして、画像クロップ用に本リポジトリを挙げている。

## 依存関係

- READMEに記載された導入方法は `pnpm add react-easy-crop` または `npm install react-easy-crop --save`。Reactコンポーネントとして利用する。

## 実行条件

- Cropperは親要素全体を覆う `position: absolute` で配置されるため、親要素に `position: relative` を設定する必要がある。必要なスタイルは既定で文書のheadに自動挿入される。自動挿入を無効にする場合は `disableAutomaticStylesInjection` を有効にし、パッケージ内の `react-easy-crop/react-easy-crop.css` を手動で読み込む。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `pnpm add react-easy-crop` で導入し、`import Cropper from 'react-easy-crop'` として読み込む。Reactコンポーネント内でcrop状態を `{ x: 0, y: 0 }`、zoom状態を `1` にし、Cropperへ `image`、`crop`、`zoom`、`aspect`、`onCropChange`、`onCropComplete`、`onZoomChange` を渡す。READMEの例では `aspect={4 / 3}` とし、親要素を `position: relative` にする。

## 変更履歴

- 2026-12-28: 初回登録
