---
name: "@joelhooks/pi-fast-jev-compaction"
genre: "coding-agent"
url: "https://github.com/joelhooks/pi-fast-jev-compaction"
flags: ["unverified"]
risk_notes: "READMEでは、判断はモデルによるもので意味的な正しさを保証しないと説明されています。また、ledgerの編集でプロンプトキャッシュが無効化され、実行頻度によってコストに影響します。README記載の機能・制限は独立実測ではありません。"
repo: "joelhooks/pi-fast-jev-compaction"
stars: 13
forks: 4
open_issues: 0
size_kb: 130
language: "TypeScript"
created: "2026-09-18"
updated: "2026-12-09"
archived: false
license: "MIT"
commits_30d: 1
commits_90d: 1
commit_cadence: "monthly"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/GitTrend0x/status/2133193140974538816"]
fetched_at: "2026-12-25T23:29:13.838839+00:00"
---

# @joelhooks/pi-fast-jev-compaction

## 出来ること

- Piの会話コンテキストから古いツール呼び出しと結果を整理します。各対象呼び出しについてJevに2つの二択質問を送り、呼び出しと結果を残す、呼び出しを残して結果の先頭部分だけ残す、または両方を除く判断を適用します。ユーザー文やアシスタント文などは維持し、JSONLのセッションファイルは書き換えず、モデルに送るコンテキストだけをフィルタします。

## 目的・背景

- この拡張は履歴整理の第1層として設計されており、要約・書き換え・メモリ作成は行いません。整理で十分なコンテキストを空けられない場合は、Pi内蔵のsummary compactionに処理を委ねます。

## 依存関係

- READMEはPi 0.85.1拡張と説明し、Jevの`/v1/systemone` endpointを使用します。利用には`TYPESAFE_API_KEY`環境変数またはキーを標準出力するコマンドの設定が必要です。

## 実行条件

- README記載の対象環境はNode 24.18およびPi 0.85.1です。APIキーを設定してPiを起動します。設定は`~/.pi/agent/settings.json`または信頼済みプロジェクトの`.pi/settings.json`に`fastJevCompaction`として追加できます。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Piにインストールするには`pi install git:github.com/joelhooks/pi-fast-jev-compaction`を実行します。インストールせず1回だけ使う場合は`pi -e git:github.com/joelhooks/pi-fast-jev-compaction`を使います。APIキーを環境変数または`apiKeyCommand`で設定し、必要に応じて設定ファイルでモデルや整理条件を調整します。

## 変更履歴

- 2026-12-25: 初回登録
