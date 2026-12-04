---
name: "Gemini API skills"
genre: "coding-agent"
url: "https://github.com/google-gemini/gemini-skills"
repo: "google-gemini/gemini-skills"
flags: ["unverified"]
risk_notes: "READMEは、スキル追加でAPIコード生成の正確性がGemini 3 Flashで87%、Gemini 3.1 Proで96%になったと評価結果を報告しています。これはREADME記載の評価であり、ここでは独立検証していません。"
stars: 5029
forks: 548
open_issues: 16
size_kb: 386
language: "Python"
created: "2026-02-06"
updated: "2026-12-02"
archived: false
license: "Apache-2.0"
commits_30d: 13
commits_90d: 48
commit_cadence: "weekly"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/jackluos3lpo/status/2128044576112038355"]
fetched_at: "2026-12-03T03:47:15.261528+00:00"
---

# Gemini API skills

## 出来ること

- Gemini APIを使ったテキスト生成、マルチターンチャット、ストリーミング、関数呼び出し、構造化出力、画像・音声生成、Voice Design、Voice Replication、Deep Researchなどの開発を支援するスキルを収録。Gemini Live APIのリアルタイム音声・動画・テキスト処理や、Gemini Omni 1.2 Flashによる動画生成・編集を扱うスキルもあります。

## 目的・背景

- READMEでは、モデルの学習後に変わるSDKやAPIのベストプラクティスに関する知識ギャップを補うため、Gemini APIを使うアプリ開発向けのコンテキストを提供すると説明しています。

## 依存関係

- READMEに記載されたインストール方法には、Vercel skills CLI、Context7 skills CLI、Antigravity、Claude Code、Cursor、OpenAI Codexがあります。gemini-api-devはPythonとTypeScriptのSDKを扱うと記載されています。

## 実行条件

- 各スキルは対応するコーディングアシスタントやCLIに導入して利用します。READMEには各環境向けの導入コマンドまたは操作が記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Vercel skills CLIの場合、リポジトリを指定して `npx skills add google-gemini/gemini-skills --list` でスキル一覧を確認し、個別導入は `npx skills add google-gemini/gemini-skills --skill gemini-api-dev` を実行します。

## 変更履歴

- 2026-12-04: 初回登録
