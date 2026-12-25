---
name: "Prompt Optimizer"
genre: "prompt-design"
url: "https://github.com/linshenkx/prompt-optimizer"
flags: ["unverified"]
risk_notes: "機能と改善効果は作者のREADMEに基づく。出力品質の改善幅や対応モデルごとの動作は独立検証されていない。実行時の詳細な依存バージョンは取得済みREADMEでは確認できない。 GitHub APIでライセンスを確認できていません。"
repo: "linshenkx/prompt-optimizer"
stars: 44075
forks: 4919
open_issues: 1
size_kb: 68840
language: "TypeScript"
created: "2025-02-12"
updated: "2026-12-24"
archived: false
license: "unknown"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/Manorgw/status/2136250822258466955"]
fetched_at: "2026-12-25T04:48:40.171371+00:00"
---

# Prompt Optimizer

## 出来ること

- システム・ユーザープロンプト、変数テンプレート、複数メッセージの文脈を最適化できる。同一タスクでモデルや設定を比較し、プロンプトの版や実例を保存できるとREADMEは説明している。

## 目的・背景

- 目的や制約、出力構造を整理し、元のプロンプトと最適化版の応答を比較する。変数テンプレートを使うことで、入力を変えながら指示を再利用する設計。

## 依存関係

- モデルへのリクエストは設定したサービスに送られる。READMEはOpenAI、Gemini、DeepSeekなどとの連携を挙げている。具体的な依存バージョンは不明。

## 実行条件

- Web、デスクトップ、Chrome拡張、Dockerでの利用をREADMEが案内している。MCP連携はstdioを使用する。各方式のOS要件や必要な認証条件の詳細は取得範囲では不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 手入力やテンプレートからプロンプトを用意する。最適化を実行し、同じモデルで元の版と最適化版を比較する。必要に応じて変数を変えて試し、再利用する版をお気に入りに保存する。

## 変更履歴

- 2026-12-25: 初回登録
