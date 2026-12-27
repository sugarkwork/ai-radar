---
name: "Open-Claude"
genre: "coding-agent"
url: "https://github.com/armand0e/open-claude-desktop"
repo: "armand0e/open-claude-desktop"
license: "MIT"
stars: 2
language: "JavaScript"
created: "2026-11-22"
updated: "2026-11-22"
forks: 0
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 1
size_kb: 10332
archived: false
flags: ["unverified"]
risk_notes: "README冒頭はWindowsとLinux向けと説明していますが、実行要件はWindowsと記載されています。Linuxでの実行条件はREADME内で確定できません。READMEの機能説明と手順は作者の記述で、独立した動作確認ではありません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/ai_hakase_/status/2124806669951435037"]
fetched_at: "2026-12-27T11:22:36.126934+00:00"
---

# Open-Claude

## 出来ること

- READMEによると、ローカルモードのChatとCodeを備え、OpenAI Chat Completions互換の接続先およびAnthropic Messages接続を利用できます。モデル・エンドポイント設定、会話やCodeセッションの保存、ファイル・検索・シェル等のツール、MCP設定も説明されています。これらはREADMEに記載された機能説明です。

## 目的・背景

- 作者は、Claude Desktopの観測可能な挙動を根拠にシェルとバックエンド契約を再構成する独立プロジェクトと説明しています。READMEには元のTypeScriptやビルドシステム等をバイト単位で復元できない旨も記載されています。

## 依存関係

- README記載の実行要件はNode.js 22以降または24以降、npmです。開発起動では別途モデル/API接続先を設定できます。

## 実行条件

- READMEの手順は `npm ci`、`npm run build`、`npm start`。実行要件欄はWindowsとしています。冒頭説明にはLinuxも含まれていますが、Linuxの実行条件は記載から確定できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- WindowsでNode.js 22以降または24以降とnpmを用意し、リポジトリで `npm ci`、`npm run build`、`npm start` を実行する手順がREADMEに掲載されています。

## 変更履歴

- 2026-12-27: 初回登録
