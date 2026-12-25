---
name: "Token控制台（WorkBuddy Console）"
genre: "model-serving"
url: "https://github.com/walter-io/workbuddy-console"
flags: ["unverified"]
risk_notes: "READMEはアカウント切り替え時にWorkBuddyプロセスを終了すること、会話コピーが次回起動時にクラウドへアップロードされることを説明している。対話タスク補完では無料モデルが使えない場合に有料モデルへ切り替わる。個別サービスの利用条件や無料枠の継続性は添付資料からは確認できない。"
repo: "walter-io/workbuddy-console"
stars: 65
forks: 10
open_issues: 0
size_kb: 4935
language: "JavaScript"
created: "2026-10-13"
updated: "2026-12-12"
archived: false
license: "MIT"
commits_30d: 24
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/KAIBLUEXK/status/2133775386077221236"]
fetched_at: "2026-12-25T03:30:11.017337+00:00"
---

# Token控制台（WorkBuddy Console）

## 出来ること

- READMEによると、WorkBuddyのアカウント切り替え、認証情報更新、会話コピー、Token・ポイント統計、無料モデルの検索と設定ができる。ローカルの逆プロキシはOpenAI Chat Completions、Anthropic Messages、OpenAI Responses、Geminiの各形式を提供すると説明されている。

## 目的・背景

- WorkBuddyのアカウントと使用量をローカルで管理し、Claude CodeやCodex CLIなどからWorkBuddyの対話機能に接続するためのデスクトップツール。READMEには国内版と国際版のデータ保存先を分けて扱う設計が記載されている。

## 依存関係

- デスクトップ版はReleaseのインストーラーを使用する。ソースからの実行ではNode.jsとnpmを使用し、デスクトップ起動にはElectronを使用する。

## 実行条件

- README記載の配布対象はWindows 10/11 64ビット、macOS Apple Silicon、macOS Intel。macOS版はApple公証を受けていないと記載されている。逆プロキシは初期状態で無効。アカウント追加にはWorkBuddyのQRログインまたは既存のローカルログイン状態の取り込みを使用する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. GitHub ReleasesからOSに対応したインストーラーを取得して起動する。2. 「workbyddy → 账号切换」でQRログインまたはローカルログイン状態の取り込みを選ぶ。3. API接続が必要なら「反向代理」を有効にし、Base URLとAPI Keyをコピーして対象クライアントに設定する。4. 「Token 统计」「积分统计」で使用量を確認する。自動巡検は必要に応じて設定する。

## 変更履歴

- 2026-12-25: 初回登録
