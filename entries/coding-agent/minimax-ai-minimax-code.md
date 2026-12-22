---
name: "MiniMax Code"
genre: "coding-agent"
url: "https://github.com/MiniMax-AI/minimax-code"
flags: ["unverified"]
risk_notes: "トークン57%削減と品質比較は作者の報告。独立実測は未確認。外部サービスの料金・利用上限は添付READMEでは確認できない。"
repo: "MiniMax-AI/minimax-code"
stars: 3954
forks: 454
open_issues: 259
size_kb: 40461
language: "TypeScript"
created: "2026-06-01"
updated: "2026-12-18"
archived: false
license: "MIT"
commits_30d: 10
commits_90d: 100
commit_cadence: "weekly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/Chenfacai0/status/2134550367434317829"]
fetched_at: "2026-12-21T07:10:01.832103+00:00"
---

# MiniMax Code

## 出来ること

- 対話型CLI、CI向けの非対話実行、TypeScript・Python SDK、ACPエディター接続を提供。既定のQuickJSによるツール並列実行と出力の絞り込み、会話の自動圧縮、子エージェントへの委任を備える。Bunnyはプレビュー版の並行作業調整機能。

## 目的・背景

- コーディングエージェントのトークン消費と作業管理の負担を抑える設計。作者は同一M4チェックポイントを8種類の実行基盤と230タスクで比較し、Claude Codeと同等の品質で57%少ないトークンを使用したと報告している。個別タスクでの削減率は保証されない。

## 依存関係

- CLIの互換性表示はNode.js 22.19以降、24.2以降、25、26。MiniMaxアカウント／Token Plan、または対応プロトコルのAPIキーを使用。OpenAI Completions、OpenAI Responses、Anthropic Messages、Google Geminiの接続をREADMEが説明している。

## 実行条件

- README記載の版はv0.8.5。対話起動はmcode、非対話実行はmcode exec。管理サービスにはネットワークとアカウント認可が必要。画像・PDF・音声・動画は対応を宣言したモデルに依存する。第一者コードの既定ライセンスはMITと表示されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuick StartからCLIを導入し、MiniMaxアカウントでサインインするか対応APIキーを設定する。端末でmcodeを起動する。CIではmcode execを使用。直接ツール呼び出しに切り替える場合は --no-ptc を指定する。

## 変更履歴

- 2026-12-22: 初回登録
