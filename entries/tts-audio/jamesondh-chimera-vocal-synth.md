---
name: "CHIMERA"
genre: "tts-audio"
url: "https://github.com/jamesondh/chimera-vocal-synth"
repo: "jamesondh/chimera-vocal-synth"
license: "MIT"
stars: 2967
language: "Rust"
created: "2026-11-05"
updated: "2026-11-23"
forks: 380
open_issues: 48
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 22398
archived: false
flags: ["unverified"]
risk_notes: "READMEによると、Windows向けプラグインは未リリースです。多言語の音声品質や実際の動作は独立確認していません。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/Ryrenz/status/2119642389354569824"]
fetched_at: "2026-11-23T01:35:54.365568+00:00"
---

# CHIMERA

> 出典の確認日時: 2026-11-23 01:35 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- READMEによると、ブラウザー上で声道を物理シミュレーションして音声を生成します。舌・唇・顎を操作して演奏するPlay、英語・トルコ語の文章またはIPAから発話を作るSpeak、英語・トルコ語・韓国語・ロシア語の歌詞を歌わせるSing、口の動きによるビートボックス、鳥・アザラシ・ワニ・ゾウの音声モデルを備えます。CLAP/VST3/AUプラグインもあります。

## 目的・背景

- サンプル音源やニューラル音声ではなく、肺・声帯・声道などの物理モデルで音を作る単一の声楽器を目指しています。READMEでは、声を複数言語で話し歌わせる方針と、UI表示は英語のままにする方針を説明しています。

## 依存関係

- README記載のブラウザー開発環境ではRust、`wasm32-unknown-unknown`ターゲット、Bunが必要です。Mac向けプラグインを自分でビルドする場合は、これらに加えてXcodeのコマンドラインツールが必要です。

## 実行条件

- `bun install`の後、`bun run dev`でWasmをビルドし、Vite開発サーバーを起動します。AudioWorkletにはセキュアコンテキストが必要なため、localhostまたはHTTPSで開きます。READMEによるとWindows向けプラグインは未リリースです。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ブラウザーで試す場合は、リポジトリで`bun install`を実行し、続けて`bun run dev`を実行します。表示されたlocalhostのURLを開きます。

## 変更履歴

- 2026-12-05: 初回登録
