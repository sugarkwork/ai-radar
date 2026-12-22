---
name: "Clipy"
genre: "other"
url: "https://github.com/clipy-recorder/clipy"
flags: ["unverified"]
risk_notes: "対応OSの完全な一覧、各機能の依存バージョン、外部サービス利用時の料金は添付READMEでは確定できない。"
repo: "clipy-recorder/clipy"
stars: 4427
forks: 4866
open_issues: 121
size_kb: 8614
language: "Rust"
created: "2026-11-22"
updated: "2026-12-10"
archived: false
license: "Apache-2.0"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/naka_1717/status/2134899166669123721"]
fetched_at: "2026-12-21T10:41:43.319571+00:00"
---

# Clipy

## 出来ること

- READMEによると、画面・音声の録画やYouTube、Loom、Xの動画、ローカル動画の取り込みに対応する。文字起こし、要点、スクリーンショット、時刻を recording.arec にまとめ、Codexなどに渡せる。

## 目的・背景

- バグ報告やデモの内容を、画面上の操作と発話を含めて人やAIに共有するためのツール。READMEではクリックや描画などを手掛かりに要点を抽出すると説明している。

## 依存関係

- Codex向け手順では npm と @clipy/cli を使用する。画像抽出には ffmpeg を使用。文字起こしにはmacOSのApple speech、Parakeet、Whisper、または字幕を利用すると説明されている。

## 実行条件

- READMEではローカル処理とClaude Code向けのログイン不要の手順を案内している。任意でOllama、LM Studioまたは自身のキーを使うモデルを追加できる。配布アプリはMacとWindows向けと記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Codex向けにREADMEが示す手順は以下。
```bash
npm i -g @clipy/cli
clipy agents install codex
clipy context import "https://www.youtube.com/watch?v=<id>"
```
生成されたフォルダー内の recording.arec をエージェントに渡す。

## 変更履歴

- 2026-12-22: 初回登録
