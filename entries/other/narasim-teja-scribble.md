---
name: "Scribble on the brain"
genre: "other"
url: "https://github.com/narasim-teja/scribble"
flags: ["unverified"]
risk_notes: "配布済みモデル自体の利用ライセンスはREADMEからは確認できない。コード、学習データ、脳の形状にはそれぞれ異なるライセンスの記載がある。"
repo: "narasim-teja/scribble"
stars: 30
forks: 3
open_issues: 0
size_kb: 863
language: "TypeScript"
created: "2026-11-22"
updated: "2026-11-25"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 33
commit_cadence: "monthly"
type: "repo"
added: "2026-12-30"
first_seen: "2026-12-30"
sources: ["https://x.com/ai_hakase_/status/2125788136647106671"]
fetched_at: "2026-12-30T01:12:38.215486+00:00"
---

# Scribble on the brain

## 出来ること

- PNGに格納された1ビット言語モデルの重みを脳の表面に表示し、ブラシで重みを乱したときの文章生成の変化を、変更していないモデルと比較できる。Healで重みを元に戻せる。

## 目的・背景

- READMEによると、モデルはTinyStoriesで学習した5層のGPTで、白黒ピクセルに1ビット重み、同じPNGの独自チャンクに埋め込みなどの数値を格納する。脳の形状は重みの表示用であり、モデル自体の構造を表すものではない。

## 依存関係

- ページのローカル実行にはBunが必要。WebAssemblyカーネルの再ビルドにはRust、独自モデルの学習にはuvが必要。

## 実行条件

- READMEにはブラウザで動作するデモとローカル実行手順が示されている。ローカル実行時のデータ取得コマンドは学習済みモデル画像と脳メッシュをダウンロードする。対応ブラウザやOSの具体的な条件はREADMEから確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公開デモを開く場合は https://scribble.narasim.me/ にアクセスする。ローカルではBunを用意し、リポジトリのwebディレクトリで `bun install`、`bun run data`、`bun run dev` を順に実行する。

## 変更履歴

- 2026-12-30: 初回登録
