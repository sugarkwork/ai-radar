---
name: "serve-sim"
genre: "coding-agent"
url: "https://github.com/EvanBacon/serve-sim"
repo: "EvanBacon/serve-sim"
license: "Apache-2.0"
stars: 3042
language: "TypeScript"
created: "2026-04-29"
updated: "2026-12-31"
forks: 174
open_issues: 21
commits_30d: 15
commit_cadence: "weekly"
commits_90d: 85
size_kb: 13146
archived: false
flags: ["unverified"]
risk_notes: "対応環境はmacOS、Xcode Command Line Tools、Node.js 20以降、Apple Silicon（arm64）です。Intel Macでは同梱ヘルパーを実行できません。Xcode 27のキーボード入力にはDevice Hubの起動、対象シミュレーターの表示と前面化、およびmacOSのアクセシビリティ許可が必要となる場合があります。実用上の再現性は独立検証していません。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/shenxiankk/status/2130157169232556074"]
fetched_at: "2027-01-02T07:09:57.311482+00:00"
---

# serve-sim

## 出来ること

- 起動済みApple Simulatorの画面をブラウザーへ最大60 FPSで配信し、ジェスチャーやキーボード操作をシミュレーターへ転送します。READMEにはログ転送、画像・動画のドラッグ＆ドロップ、iOS・iPad・Apple Watch対応も記載されています。

## 目的・背景

- ホストされたシミュレーターのテスト環境をローカルで先に試し、準備を速める用途として説明されています。リモートMac上で起動し、配信URLをトンネル経由で公開すれば、利用者がローカルで動かす場合のように操作できると作者は述べています。

## 依存関係

- README記載の実行要件はmacOS、Xcode Command Line Tools（`xcrun simctl`）、保守中のNode.js LTS（Node.js 20以降）です。`bun`はCLIの実行に不要です。カメラ注入用ヘルパーにはmacOS 14以降が必要です。

## 実行条件

- Apple Silicon（arm64）専用で、同梱の`serve-sim-bin`はIntel（x86_64）Macでは動作しません。Xcode 27でキーボード入力を使う場合、Device Hubを起動し対象シミュレーターのウィンドウを表示して前面に置く必要があります。macOSのアクセシビリティ許可が必要となる場合があります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Node.jsとXcode Command Line Toolsを用意し、起動済みシミュレーターがある状態で`npx serve-sim`を実行します。READMEは既定でlocalhost:3200にプレビューサーバーを起動すると記載しています。CLIでは`serve-sim gesture '<json>'`、`serve-sim type <text>`、`serve-sim screenshot [file]`などを利用できます。

## 変更履歴

- 2027-01-02: 初回登録
