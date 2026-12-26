---
name: "draum"
genre: "agent-framework"
url: "https://github.com/prometheion/draum"
repo: "prometheion/draum"
license: "Apache-2.0"
stars: 25
language: "TypeScript"
created: "2026-12-06"
updated: "2026-12-06"
forks: 2
open_issues: 1
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 1236
archived: false
flags: ["unverified"]
risk_notes: "READMEの説明および実行例に基づく登録。実機での動作や再現性は独立確認していない。利用にはNode.js 20.19+または22.12+、Playwright Chromiumが必要。README記載では依存するskapはnpm未公開で、隣接するthreeforge checkoutが必要。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/cutetoxicguy/status/2132460602929168591"]
fetched_at: "2026-12-26T16:38:15.370781+00:00"
---

# draum

## 出来ること

- Three.jsを基盤とする、AIエージェント向けのゲームエンジン。ゲームを通常のJavaScriptファイルで構成し、Godot風のノードツリー、シーン、スクリプト、シグナル、入力マッピングを利用できる。CLIはChromiumでヘッドレス実行し、スクリプト入力、状態出力・時間指定トレース、スクリーンショット、記録のリプレイ、プレイテストを行う。ブラウザのstudioではゲームを再生しながら一時停止・ステップ実行やノード確認、3Dシーン編集、スクリプト編集ができる。READMEのデモでは入力時刻が遅れてプレイヤーが足場から落ち、リセットされる状態をトレースで示している。これらはREADMEに記載された機能・例であり、独立した実動作確認ではない。

## 目的・背景

- ゲームのファイルを既存のエージェント用ツールで編集できるようにし、CLIで実行結果をエージェントへ返す設計。人間向けstudioは同じファイル群を操作・確認する画面として説明されている。

## 依存関係

- READMEによるとThree.js、Rapier物理、ZzFX音声を使用。3Dモデルはskapアセットとして読み込み、skapはnpm未公開のため隣接ディレクトリにthreeforge checkoutを置いてインストール・ビルドする手順が記載されている。

## 実行条件

- README記載の要件はNode.js 20.19+または22.12+。PlaywrightのChromiumをインストールし、依存関係のインストールとビルド後にCLIを利用する。READMEはNode 20でcookieとcontent-dispositionの警告が出るが動作すると説明している。studioはブラウザで利用する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順: リポジトリをcloneしてディレクトリへ移動し、`npm install`、`npx playwright install chromium`、`npm run build`、`npm link`を実行（または`node bin/draum.js`を利用）。`draum init my-game`でスターターを生成し、`cd my-game`、`draum check`で確認。`draum see --at 0,1,2 --hold right`で指定時刻の状態を確認し、`draum dev`でstudioを起動する。

## 変更履歴

- 2026-12-26: 初回登録
