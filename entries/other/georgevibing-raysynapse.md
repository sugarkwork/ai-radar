---
name: "RaySynapse"
genre: "other"
url: "https://github.com/georgevibing/raysynapse"
repo: "georgevibing/raysynapse"
license: "MIT"
stars: 136
language: "C++"
created: "2026-12-17"
updated: "2026-12-26"
forks: 19
open_issues: 0
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 376098
archived: false
flags: ["unverified"]
risk_notes: "READMEの機能・対応環境の記述を確認した。投稿にある「26件のビルド済みレシピ」「CLI全コマンドがJSON」「Web版のNode.js 24要件」は添付READMEでは確認できず、ここでは掲載内容として確定しない。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/KOF97AI/status/2136629746171797619"]
fetched_at: "2026-12-26T15:29:58.951588+00:00"
---

# RaySynapse

## 出来ること

- C++23製のリアルタイム3Dゲーム向けレンダラー。READMEによると、同じC++とSlangシェーダーからWindows向けDirect3D 12実行ファイルとWebGPUページをビルドできる。物理ベースマテリアル、画像ベース照明、太陽光のカスケードシャドウ、多数のローカルライト、スケルタルアニメーションなどを備え、Blenderで作成したライト・カメラ・インスタンスを含むレベルを読み込める。レベル保存後に実行中のゲームを更新する機能もREADMEに記載されている。

## 目的・背景

- 既存のゲームループやゲームルール、アートディレクションを保ちながら、シーンとカメラを受け取って描画処理を担うレンダラーとして説明されている。AIエージェント向けのガイド、レシピ、設定、エラー修正案の説明もある。これらのAI向け機能の安定性や実用効果は独立に確認していない。

## 依存関係

- READMEのQuick startではNode.js 24とGitが必要。WindowsではVisual Studio 2022以降と「Desktop development with C++」を追加する。ブラウザー向けには別途Webツールチェーンが必要とあるが、詳細はREADME内のスターターガイド参照。

## 実行条件

- READMEに記載された対応環境はWindows 10/11のDirect3D 12、およびWebGPU対応のデスクトップChromiumブラウザー。WebGPUを提供する他のブラウザーや端末でも動く場合があるが、端末ごとのテストを案内している。ネイティブのモバイル・コンソール用バックエンドとビジュアルエディターはない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuick start手順：`git clone https://github.com/georgevibing/raysynapse.git`、`cd raysynapse`、`./dev new ../my-game`、`cd ../my-game`、`./dev`。PowerShellでは`./dev.cmd`を使用。ブラウザーで実行する場合は`--web`を追加し、配布用フォルダーの作成は`./dev package`。

## 変更履歴

- 2026-12-26: 初回登録
