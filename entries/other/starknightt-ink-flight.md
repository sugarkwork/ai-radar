---
name: "Ink Flight"
genre: "other"
url: "https://github.com/StarKnightt/ink-flight"
repo: "StarKnightt/ink-flight"
license: "MIT"
stars: 5
language: "JavaScript"
created: "2026-11-19"
updated: "2026-12-06"
forks: 4
open_issues: 1
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 6
size_kb: 3499
archived: false
flags: ["unverified"]
risk_notes: "README記載のフレーム時間は作者による測定値で、独立検証はしていない。参照画像のうち4点は出典不明または帰属未検証とREADMEに記載されている。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/dextune/status/2131562177462935825"]
fetched_at: "2026-12-27T13:48:51.710261+00:00"
---

# Ink Flight

## 出来ること

- 手描きのインクと水彩風の谷を紙飛行機で飛ぶブラウザーゲーム。得点・収集要素・失敗条件はなく、キーボードとマウスで操作する。READMEによると、描画はコードで生成し、three.jsでWebGPUを使い、利用できない環境ではWebGL 2にフォールバックする。風、紙の擦れる音、旋回時の鉛筆音、簡素な音楽もノイズとオシレーターから生成する。

## 目的・背景

- ページから立体的に見えるスケッチブックの谷を飛ぶ体験を作る。作者は、画像・モデル・音声ファイルを使わず、コードによる描画と音声生成で構成したと説明している。

## 依存関係

- READMEに記載された構成要素はthree.jsとVite。実行にはNode.js 20以降とpnpmが必要。

## 実行条件

- Node.js 20以降とpnpmを用意し、リポジトリのルートで `pnpm install`、続けて `pnpm dev` を実行して、表示されたアドレスを開く。ゲーム開始時のクリックで音声も開始する。READMEにはWebGPU利用と、WebGPUがない場合のWebGL 2へのフォールバックが記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `pnpm install` を実行する。
2. `pnpm dev` を実行する。
3. 表示されたアドレスを開き、「Start flying」をクリックする。マウスで左右に旋回、前後にピッチ操作。キーボードではW/Sでピッチ、A/Dで旋回、Shiftで加速、Spaceで水平化、Mでミュート、Rで最初に戻る。

## 変更履歴

- 2026-12-27: 初回登録
