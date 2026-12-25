---
name: "jev-router"
genre: "coding-agent"
url: "https://github.com/phoem/jev-router"
repo: "phoem/jev-router"
stars: 0
forks: 0
open_issues: 0
size_kb: 58
language: "TypeScript"
created: "2026-11-12"
updated: "2026-11-18"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 7
commit_cadence: "monthly"
flags: []
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
risk_notes: ""
sources: ["https://x.com/GitTrend0x/status/2123408550374355106"]
fetched_at: "2026-12-25T04:14:30.546575+00:00"
---

# jev-router

## 出来ること

- Jev がプロンプトの難易度を評価し、Claude Code の各ターンで使用する Claude モデルを選ぶプラグイン。report モードでは選択結果を表示し、apply モードでは選択されたモデルで実行する。セッションごとに有効化でき、利用量やモデル別の選択回数も確認できる。

## 目的・背景

- プロンプトごとにモデルを選択するための Claude Code 拡張。report モードで選択結果を確認してから apply モードに切り替えられる。Jev への問い合わせに伴う費用があり、表示される費用は推定値。

## 依存関係

- function hooks（mods）を利用できる Claude Code と TypeSafe API キーが必要。キーは TYPESAFE_API_KEY 環境変数に設定する。

## 実行条件

- Claude Code の function hooks は早期アクセスで、リリース間で API が変わる可能性がある。新しいチャットではルーティングは無効。再開したチャットでは保存された状態を復元する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. TYPESAFE_API_KEY を設定する。
2. リポジトリから claude plugin install jev-router --marketplace phoem/jev-router を実行する。
3. Claude Code で /jev report を入力して選択結果を確認する。
4. 実際にモデルを切り替える場合は /jev apply を入力する。停止は /jev off。

## 変更履歴

- 2026-12-25: 初回登録
