---
name: "GameAnything"
genre: "coding-agent"
url: "https://github.com/AetherLabsAI/GameAnything"
repo: "AetherLabsAI/GameAnything"
license: "Apache-2.0"
stars: 307
language: "Python"
created: "2026-11-23"
updated: "2026-12-06"
forks: 29
open_issues: 1
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 11
size_kb: 10446
archived: false
flags: ["unverified"]
risk_notes: "機能と効果はREADMEに記載されたプロジェクト側の説明。実用性・再現性は独立確認していない。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/Machinedelusion/status/2125314258028089608"]
fetched_at: "2026-12-28T06:32:38.337390+00:00"
---

# GameAnything

## 出来ること

- 写真・動画・小説・映画などを入力し、すでに所有しているゲーム向けのMODをコーディングエージェントに作らせ、プレイテストと修正を繰り返すためのツール。READMEは、素材の投入、生成された人物・場所・場面の候補選択、MODの作成とプレイテスト、動画の確認と修正指示という流れを説明している。

## 目的・背景

- 思い出や好きな物語を、既存ゲーム内で遊べる世界にすることを目指すとREADMEに記載。MinecraftやCities: Skylinesなどの例も掲載されている。

## 依存関係

- READMEのクイックスタートはuvによるインストールと、対応するコーディングエージェントへのskill追加を案内している。ゲームごとのmod loaderとビルドツール、ffmpegが必要とされるが、必要な内容はゲームと環境に依存する。

## 実行条件

- READMEのクイックスタートでは、`uv tool install git+https://github.com/AetherLabsAI/GameAnything`、エージェントへのskill追加、`gameanything ui`の順に案内されている。READMEはClaude Code、Codex、Gemini CLI、Cursor、Copilot、OpenCode、DeepSeek Harnessを対応エージェントとして挙げている。OSや各ゲームの具体的な対応条件は、この抜粋からは確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順: 1. `uv tool install git+https://github.com/AetherLabsAI/GameAnything`でCLIをインストール。2. 使用するコーディングエージェントにGameAnything skillを追加。3. `gameanything ui`を実行し、ブラウザ画面から素材と作りたい内容を指定する。以降、エージェントがMODを作成・プレイテストし、結果へのコメントに応じて修正するという説明。

## 変更履歴

- 2026-12-28: 初回登録
