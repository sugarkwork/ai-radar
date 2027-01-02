---
name: "Mixel Studio Desktop"
genre: "coding-agent"
url: "https://github.com/mixel-games/mixel-desktop"
repo: "mixel-games/mixel-desktop"
license: "MIT"
language: "TypeScript"
flags: ["unverified"]
risk_notes: "READMEには機能・性能・サービス条件に関する作者側の主張が含まれます。独立した動作確認はしていません。リポジトリのライセンス表示はMITですが、READMEでは一部パッケージをApache-2.0とのデュアルライセンスと記載しています。利用するパッケージごとの条件を確認してください。"
stars: 114
forks: 4
open_issues: 0
size_kb: 50091
created: "2026-11-28"
updated: "2026-12-06"
archived: false
commits_30d: 3
commits_90d: 15
commit_cadence: "monthly"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/cutetoxicguy/status/2129887392345518547"]
fetched_at: "2027-01-02T10:51:53.126892+00:00"
---

# Mixel Studio Desktop

## 出来ること

- READMEによると、ローカルのゲームフォルダーと既存のコーディングエージェントを接続し、2D・3Dブラウザーゲームのプレビュー、ゲーム調整用の`tuning.json`スライダー、Gitチェックポイント、差分表示、競合を考慮したUndoを利用できます。任意機能として3Dアバター描画パッケージやマルチプレイヤーSDKも記載されています。これらの機能・性能の説明はREADMEの記載であり、独立した実測ではありません。

## 目的・背景

- ローカルのゲームプロジェクトでコーディングエージェントを利用しながら、プレビューとゲーム調整を行うためのデスクトップ作業環境およびオープンコアのゲーム開発スタックです。

## 依存関係

- 開発・ビルドの前提としてNode.js 22以上、npm 10以上、Gitが記載されています。コーディングエージェントCLI（`opencode`、`codex`、`claude`、`dsh`）は任意です。

## 実行条件

- READMEにはWindows x64、macOS arm64、Linux x64向けのデスクトップアプリと各OS用パッケージ作成コマンドが記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 任意のコーディングエージェントに`set up https://mixel.games/SKILL.md`と指示する方法、またはターミナルで`npx @mixel/cli setup`を実行して開発スキルを導入し、`npx @mixel/cli bridge --dir ./my-game`でローカル作業フォルダーを接続する方法がREADMEに記載されています。

## 変更履歴

- 2027-01-02: 初回登録
