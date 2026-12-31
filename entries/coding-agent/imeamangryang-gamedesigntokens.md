---
name: "Game Design Tokens"
genre: "coding-agent"
url: "https://github.com/Imeamangryang/GameDesignTokens"
repo: "Imeamangryang/GameDesignTokens"
license: "MIT"
stars: 16
language: "TypeScript"
created: "2026-12-29"
updated: "2026-12-30"
forks: 0
open_issues: 0
commits_30d: 18
commit_cadence: "weekly"
commits_90d: 18
size_kb: 3147
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/CY160909/status/2138579326165557391"]
fetched_at: "2026-12-31T12:49:25.527920+00:00"
---

# Game Design Tokens

## 出来ること

- AIに指示してゲームUIのシアン、画面モックアップ、実装ガイドを作成する。選んだシアンから色・フォント・間隔・動き・音のデザイントークンと、ボタンやタブなどの共用部品を作成し、ブラウザーで確認・編集できる画面HTMLを生成する。READMEでは51種類の画面候補と画面ごとの実装ガイド生成を案内している。

## 目的・背景

- READMEでは、ゲームUIのデザイン案から画面モックアップ、実装ガイドまでをAIとの対話で作り、複数画面で共通するデザイン規則と部品をまとめて扱うツールとして説明されている。

## 依存関係

- README記載の開始手順ではNode.js 20以上を用意し、リポジトリをcloneして`npm install`、`npm run build:web`を実行する。作業時はコマンド実行ができるAIを使用し、GDT専用APIキーは不要とREADMEに記載されている。

## 実行条件

- Node.js 20以上。READMEのWeb版手順は`npm run build:web`でビルドし、作業フォルダーでAIを開いて`skills/game-design-tokens/SKILL.md`を読むよう指示する。Windows向けPortable EXEのビルド手順も記載されているが、PCにインストール済みのAI CLIを使用するとの説明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `git clone https://github.com/Imeamangryang/GameDesignTokens.git`を実行してフォルダーへ移動する。2. `npm install`、`npm run build:web`を実行する。3. フォルダーでコマンドを実行できるAIを開き、`skills/game-design-tokens/SKILL.md`を読み「○○ゲームのUIを作って」と依頼する。4. 4案から選んでトークンと部品を確認し、作る画面を選択する。画面上の修正メモで調整し、最後に「実装ガイドを作って」と依頼すると`design-handoff/guide/`に画面別ガイドが作られる。

## 変更履歴

- 2026-12-31: 初回登録
