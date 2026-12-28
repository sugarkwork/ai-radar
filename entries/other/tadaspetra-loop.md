---
name: "loop"
genre: "other"
url: "https://github.com/tadaspetra/loop"
repo: "tadaspetra/loop"
license: "Apache-2.0"
stars: 301
language: "TypeScript"
created: "2026-02-07"
updated: "2026-11-09"
forks: 31
open_issues: 9
commits_30d: 0
commit_cadence: "stale"
commits_90d: 2
size_kb: 3975
archived: false
flags: ["unverified"]
risk_notes: "リアルタイム文字起こしにはElevenLabs APIキーが必要。文字起こしや自動編集の実用性・品質は独立に確認していない。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/Ziven_Coder/status/2125555735073575319"]
fetched_at: "2026-12-28T22:46:32.579788+00:00"
---

# loop

## 出来ること

- 画面、マイク、任意のカメラを同時に録画し、録画中にリアルタイム文字起こしを表示する。文字起こし区間を削除して最初の編集案を作り、タイムライン上で分割・トリム・削除・取り消し・やり直し・プレビューができる。カメラのピクチャーインピクチャーや全画面表示を区間ごとに調整し、ffmpegでMP4を書き出す。プロジェクトデータにタイムライン、録画素材、設定を保存する。これらはREADME記載の機能で、独立した実機検証はしていない。

## 目的・背景

- 画面録画、文字起こしに基づく不要区間の整理、タイムライン調整、書き出しを1つのアプリで行い、デモ、チュートリアル、操作説明、画面と話者を含む録画の編集を支援することを目的としている（READMEの説明）。

## 依存関係

- README記載の構成はElectron、ffmpeg-static経由のffmpeg、ElevenLabs Scribeのリアルタイム文字起こし、Tailwind CSS。文字起こしトークン発行にElevenLabs APIキーが必要。

## 実行条件

- README記載の要件はNode.js 22とpnpm 10。セットアップはリポジトリで `pnpm install --frozen-lockfile` を実行し、`.env.example` を `.env` にコピーして `ELEVENLABS_API_KEY` を設定、その後 `pnpm dev` で起動する。通常のローカル起動コマンドは `pnpm start`。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの基本フロー: プロジェクトを作成または開く → 画面・カメラ・マイクを選ぶ → 録画しながら文字起こしを生成 → 不要な文字起こし区間を除く → 音声からタイムライン区間を作成 → タイムラインで調整 → MP4を書き出す。

## 変更履歴

- 2026-12-28: 初回登録
