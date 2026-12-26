---
name: "TronCut"
genre: "other"
url: "https://github.com/Achuan-2/TronCut"
repo: "Achuan-2/TronCut"
license: "AGPL-3.0"
stars: 75
language: "TypeScript"
created: "2026-10-13"
updated: "2026-11-09"
forks: 4
open_issues: 3
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 100
size_kb: 12465
archived: false
flags: ["unverified"]
risk_notes: "READMEによると新バージョンのインストーラーは自動生成されず、自分でビルドする必要がある。READMEがリンクするCamtasia実プロジェクトの検証内容は未確認であり、投稿にあるテスト結果は独立確認できていない。アプリの対応言語はREADMEから確認できない。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/Chenfacai0/status/2124123915123601638"]
fetched_at: "2026-12-26T12:34:56.318375+00:00"
---

# TronCut

## 出来ること

- 画面録画後に背景・余白・角丸・カーソル表示やクリックに応じたズームを編集できる。複数トラック編集、テキスト・字幕、キーフレームアニメーション、矢印や部分ぼかしなどの注釈、動画書き出しに対応するとREADMEに記載。ローカル音声認識による字幕生成と、Windowsシステム音声・Kokoro/VITS ONNX・LuxTTS ONNXによる音声生成も案内されている。v0.4.1のCLIは編集、抽帧、文字起こし、字幕、配音、書き出しを構造化JSONで扱うとREADMEに記載。

## 目的・背景

- READMEでは、チュートリアル、デモ、文字動画向けのローカルデスクトップ制作ツールと説明されている。機能や制作効率に関する記載は作者側の説明で、ここでは独立した実機検証結果として扱わない。

## 依存関係

- 開発・ビルドにはNode.js 22以上、pnpm、Rust 1.85以上、wasm32-unknown-unknownターゲットが必要。字幕開発にはuvとPython 3.11または3.12が必要。WindowsネイティブコンポーネントのビルドにはVisual Studio 2022 C++ツールチェーン、Windows SDK 10.0.22621以上、CMakeが必要。

## 実行条件

- READMEはWindowsとmacOSをプラットフォームとして掲げる。新バージョンのインストーラーは自動生成されないため、自分でビルドする必要があると記載。開発時はPATH上のFFmpeg/FFprobeを利用でき、インストーラーにはエンジンが同梱されると説明されている。Vite単体は画面プレビューのみで、ファイル操作、録画、書き出しにはElectronが必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の開発起動手順：`git clone https://github.com/Achuan-2/TronCut.git`、`cd TronCut`、`pnpm install --frozen-lockfile`、`pnpm dev`。CLIは`pnpm build`の後に`pnpm --silent cli help`でヘルプを表示できる。

## 変更履歴

- 2026-12-26: 初回登録
