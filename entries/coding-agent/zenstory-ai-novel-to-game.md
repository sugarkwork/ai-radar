---
name: "NovelToGame"
genre: "coding-agent"
url: "https://github.com/zenstory-ai/novel-to-game"
repo: "zenstory-ai/novel-to-game"
license: "MIT"
stars: 1499
language: "Markdown"
created: "2026-07-18"
updated: "2026-12-31"
forks: 209
open_issues: 0
commits_30d: 8
commit_cadence: "weekly"
commits_90d: 50
size_kb: 310454
archived: false
flags: ["unverified"]
risk_notes: "READMEでは、利用可能なビルドツールや実行環境は利用者のローカル環境に依存すると説明されています。対象OSの一覧や各ツールの対応条件は、このREADME本文からは確認できません。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/ren_ai_coach/status/2136696424876372362"]
fetched_at: "2027-01-02T00:33:36.853689+00:00"
---

# NovelToGame

## 出来ること

- READMEによると、5つのAgentスキルで小説を通読して設定を整理し、ゲームの玩法・世界・美術を計画してから、ローカルで利用できるツールを使って構築します。新規プレイヤー視点のプレイテストと、起動・描画・入力・主ループ・結末・再開の確認も手順に含まれます。対応するAgent CLIとしてClaude Code、Codex、Kimi Codeが記載されています。

## 目的・背景

- 小説に書かれた事実とゲーム向けの追加設定を分け、原著の出典を記録しながら、企画からプレイ可能なゲームと企画資料までを作るためのスキル群です。READMEはブラウザーゲーム2例と、設計資料・プレイテスト記録の例を紹介しています。

## 依存関係

- README記載の導入前提はClaude Code、Codex、またはKimi Codeと、ターミナルで実行できるnpx（Node.js）です。ゲーム構築に使うツールはローカル環境で利用可能なものを確認して選ぶと説明されています。

## 実行条件

- READMEにはKimi Codeのネイティブプラグイン導入条件としてバージョン0.27以上が記載されています。対象OSや、例示された各ゲームエンジン・生成ツールの個別の実行条件は本文から確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 対応するCLIを用意し、README掲載のnpx skills addコマンドでインストールします。Codexでは `npx skills add zenstory-ai/novel-to-game -g -y -a codex -s '*'`、呼び出しは `$novel-to-game` と記載されています。導入後、原著と希望するプラットフォームやエンジンを指定して利用します。

## 変更履歴

- 2027-01-02: 初回登録
