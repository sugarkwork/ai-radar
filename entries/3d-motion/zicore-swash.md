---
name: "Swash"
genre: "3d-motion"
url: "https://github.com/Zicore/swash"
repo: "Zicore/swash"
license: "MIT"
stars: 201
language: "TypeScript"
created: "2026-12-18"
updated: "2026-12-18"
forks: 36
open_issues: 0
commits_30d: 16
commit_cadence: "weekly"
commits_90d: 16
size_kb: 95139
archived: false
flags: []
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/dextune/status/2134302484172619830"]
fetched_at: "2026-12-21T18:47:04.653765+00:00"
---

# Swash

## 出来ること

- READMEによると、three.jsとWebGPUを使って海・波・砂をGPU上でリアルタイムにシミュレートし、波の遡上、泡、濡れた砂、足跡状の跡を表現します。石を投げたり砂を掘ったりしながら一人称視点で歩けます。波音はシミュレーションからリアルタイム合成されます。写真モードでは設定を調整して、UIなしの高解像度PNGを保存できます。

## 目的・背景

- READMEでは、砕けた波のあとに浜を上り、再び戻る薄い水の流れを「swash」と説明しています。この浜辺の現象をブラウザー内でリアルタイムに表現するプロジェクトです。

## 依存関係

- 開発・ビルドにはNode 22とGit LFSが必要です。READMEの実行手順はnpmを使います。シミュレーションにはthree.jsとWebGPUを使用します。

## 実行条件

- ライブ版はWebGPU対応ブラウザーが必要です。READMEの例はChromeまたはEdgeのバージョン113以降です。ローカル開発ではNode 22とGit LFSを用意し、clone前に`git lfs install`を実行します。

対応言語: READMEに明記されたUI言語は英語とドイツ語です。自然言語入力・生成など、UI以外の言語対応はREADMEから確認できません。（出典: https://github.com/Zicore/swash）
日本語対応: UI言語として確認できるのは英語とドイツ語で、日本語UIの記載はありません。日本語の入力・出力対応は不明です。（出典: https://github.com/Zicore/swash）

## 最短手順

- README記載のローカル手順: `git lfs install`を実行してからリポジトリをcloneし、`npm install`、`npm run dev`の順に実行します。ビルドは`npm run build`、型チェックのみは`npm run check`、ビルド結果の確認は`npm run preview`です。画面をクリックするとマウスを捕捉し、W/A/S/Dまたは矢印キーで移動、Escで一時停止メニューを開きます。写真モードはP、撮影はEnterです。

## 変更履歴

- 2026-12-22: 初回登録
