---
name: "Editkin"
genre: "other"
url: "https://github.com/Hao0321/Editkin"
repo: "Hao0321/Editkin"
license: "GPL-3.0"
stars: 1121
language: "TypeScript"
created: "2026-09-23"
updated: "2026-12-05"
forks: 149
open_issues: 55
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 31
size_kb: 56375
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿は「完全無料・永久商用」と主張するが、READMEによれば0.15.0-preview.20261029までのソースはGPLで、0.16.0以降はプロプライエタリソフトウェア。投稿の利用条件はREADMEで確認できない。 投稿の「完全無料・永久商用」は、このREADMEでは確認できません。READMEによれば、このリポジトリのソースは0.15.0-preview.20261029まででGPL提供、0.16.0以降はプロプライエタリソフトウェアです。リリース版の利用条件は当該版の資料で確認してください。自動編集の品質は実素材で要確認です。"
type: "repo"
added: "2026-12-06"
first_seen: "2026-12-06"
sources: ["https://x.com/awe0_io/status/2129034930885906886"]
fetched_at: "2026-12-06T10:34:17.104903+00:00"
---

# Editkin

## 出来ること

- ローカル優先の動画編集アプリで、編集可能なタイムライン、共有EditGraph、AIツール向けの構造化コマンドを備えます。Video Autopilot Kitをエージェントが読み、素材を確認して編集可能なv4プランを準備・監査・適用し、レンダリングする構成です。編集上の判断はエージェントが行い、Editkinは編集エンジンを提供するとREADMEは説明しています。

## 目的・背景

- このリポジトリはコミュニティ向けソース版です。READMEは、メンテナーの非公開クリエイティブ素材、モデル重み、署名資格情報、ビルド済みメディアランタイムなどを含まないと説明しています。自動編集には、別途Video Autopilot KitとMCP対応エージェントを組み合わせます。

## 依存関係

- エージェント連携にはVideo Autopilot KitとCodex、Claude CodeなどのMCP対応エージェントが必要です。高度なレンダリング、フォント、色変換、字幕、ネイティブモデル機能では別途取得する依存物が必要な場合があります。

## 実行条件

- ソースビルドにはNode.js 22.13以降が必要です。ネイティブのデスクトップビルドにはRust stableとプラットフォーム固有のメディアランタイムも必要です。ブラウザー版では動画を書き出せず、プロジェクトJSONのダウンロードのみです。ローカルWhisperやFFmpegを使う自動処理、動画出力にはデスクトップ版が必要です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- エージェント連携を開発する場合は、Video Autopilot Kitをインストールまたはcloneし、Editkin起動前に`EDITKIN_VIDEO_AUTOPILOT_SKILL`をKit内の`codex-skill/video-autopilot/SKILL.md`の絶対パスに設定します。エージェントのMCP設定から`npm run mcp`でEditkinを起動し、エージェント側のセッションでも同じKitを使います。ソースビルドは新規checkoutから`npm ci`、`npm test`、`npm run build`、`npm run dev`の順に実行します。

## 変更履歴

- 2026-12-06: 初回登録
