---
name: "Color Thief"
genre: "other"
url: "https://github.com/lokesh/color-thief"
repo: "lokesh/color-thief"
license: "MIT"
stars: 13681
language: "TypeScript"
created: "2011-11-01"
updated: "2026-08-03"
forks: 1307
open_issues: 2
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 3486
archived: false
flags: []
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/Danmo_lab/status/2135190603780718756"]
fetched_at: "2026-12-22T13:24:30.787378+00:00"
---

# Color Thief

## 出来ること

- 画像の代表色、指定色数のパレット、Vibrant や Muted などの色を抽出できる。HEX、RGB、CSS形式への変換やコントラスト比の取得に対応するとREADMEは説明している。ブラウザーでは画像の一部を指定した抽出や、動画などの色の変化の監視も可能。

## 目的・背景

- 写真やイラストから配色を取り出し、デザインやUIの色選びに利用するライブラリ。READMEではRGBとOKLCHによる色の量子化を説明している。

## 依存関係

- READMEはランタイム依存なしと記載する一方、Node.jsでの画像デコードには sharp を使用すると説明している。CLI用の colorthief-cli は sharp を同梱するとされる。

## 実行条件

- ブラウザーとNode.jsに対応。同期APIはブラウザー専用。Node.jsでは非同期APIにファイルパスまたはBufferを渡す。対応する最低バージョンは添付READMEの範囲では不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ブラウザー向けに npm install colorthief を実行する。読み込み済みの画像要素を取得し、colorthief から getColorSync と getPaletteSync をインポートする。getColorSync(img).hex() で代表色を取得し、getPaletteSync(img, { colorCount: 5 }) で5色のパレットを取得する。Node.jsでは getColor('/path/to/image.jpg') を await する。

## 変更履歴

- 2026-12-22: 初回登録
