---
name: "OhMyGame"
genre: "coding-agent"
url: "https://github.com/WhiteTowerAI/ohmygame"
repo: "WhiteTowerAI/ohmygame"
license: "Apache-2.0"
stars: 3276
language: "TypeScript"
created: "2026-08-11"
updated: "2026-11-23"
forks: 406
open_issues: 25
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 144783
archived: false
flags: ["unverified"]
risk_notes: "ベータ版。Windows版はコード署名されておらず、初回インストール時にSmartScreenの警告が出る場合がある。リリース版は使用状況データとクラッシュレポートを送信するが、設定から無効化できる。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/goan999999/status/2124392498642751983"]
fetched_at: "2026-11-23T21:23:01.513536+00:00"
---

# OhMyGame

> 出典の確認日時: 2026-11-23 21:22 UTC ～ 2026-11-23 21:23 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- AIエージェントにゲームの設計文書作成、コード記述、ライブプレビュー、プレイテストをさせるゲーム制作スタジオ。画像・動画・3Dモデル・アニメーション・音声・効果音・音楽の生成と整理、ブラウザーで遊べるリンクへの公開にも対応するとREADMEは説明している。プラグインでGodot、Unity、Unreal Engine、Blenderなどを扱える。Claude Code、Codex、OpenCodeまたは40以上のモデルプロバイダーを利用者自身のキーで接続でき、アプリの機能をMCP経由で外部エージェントから利用することもできる。

## 目的・背景

- ゲーム制作に必要な設計資料、コード、画像や音声などを一つのキャンバス上にまとめ、AIエージェントと制作するためのオープンソーススタジオ。READMEではベータ版とされている。

## 依存関係

- ソースからビルドする場合はBun 1.4.2以上とNode.js 22.19以上が必要。アプリはモデルを同梱せず、初回起動時にモデルプロバイダーまたは既存のコーディングエージェントを接続する。

## 実行条件

- 配布版はmacOS（Apple silicon）とWindows（x64）向け。Intel MacとLinuxはロードマップ上とREADMEに記載。ソースからはWeb rendererとローカルdaemon、またはElectronアプリを起動できる。

対応言語: READMEは操作可能な自然言語の対応範囲を示していない。（出典: https://github.com/WhiteTowerAI/ohmygame）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- macOS（Apple silicon）またはWindows（x64）向けの配布版をREADMEのDownloadから入手し、初回起動時にモデルプロバイダーか既存のコーディングエージェントを接続する。ソースから試す場合はREADME記載の前提環境を用意し、`git clone https://github.com/WhiteTowerAI/ohmygame.git`、`cd ohmygame`、`bun install --frozen-lockfile`、`bun run dev`（または`bun run dev:desktop`）を実行する。

## 変更履歴

- 2026-12-05: 初回登録
