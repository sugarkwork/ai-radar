---
name: "PC Shader"
genre: "other"
url: "https://github.com/schani/pc-shader"
repo: "schani/pc-shader"
license: "unknown"
stars: 7
language: "HTML"
created: "2026-12-14"
updated: "2026-12-17"
forks: 1
open_issues: 0
commits_30d: 16
commit_cadence: "weekly"
commits_90d: 16
size_kb: 16693
archived: false
flags: ["unverified"]
risk_notes: "ライセンスは取得済み情報では不明。再配布・利用条件は要確認。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/dextune/status/2133872401104638103"]
fetched_at: "2026-12-23T12:42:40.210784+00:00"
---

# PC Shader

## 出来ること

- 作者のREADMEによると、WebGPUシェーダー上でx86命令の実行、VGA描画、ディスク読み込み、PCスピーカーの音声合成を行う。CRT画面で操作でき、ディスクイメージのドロップにも対応すると説明されている。

## 目的・背景

- IBM PCの動作をブラウザー内のGPUでエミュレートする。作者は頻繁に実行されるループをWGSLにコンパイルする仕組みも紹介している。

## 依存関係

- READMEが挙げる必要ソフトウェアはNode.jsとWebGPU対応ブラウザー。

## 実行条件

- ブラウザーでWebGPUを有効にする。READMEにOSやNode.jsの最低バージョンの指定はない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `git clone https://github.com/schani/pc-shader.git`
2. `cd pc-shader`
3. `node serve.mjs`
4. CRTまたはStudioを開き、FreeDOSで `WOLF`、`KEEN`、`BREAKOUT`、`PAINT`、`PIANO` のいずれかを入力してEnter。

## 変更履歴

- 2026-12-23: 初回登録
