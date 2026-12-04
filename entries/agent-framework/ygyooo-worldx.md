---
name: "WorldX"
genre: "agent-framework"
url: "https://github.com/YGYOOO/WorldX"
repo: "YGYOOO/WorldX"
license: "MIT"
stars: 1656
language: "TypeScript"
created: "2026-04-18"
updated: "2026-10-14"
forks: 280
open_issues: 5
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 4
size_kb: 146917
archived: false
flags: []
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
risk_notes: ""
sources: ["https://x.com/dextune/status/2120416233820745733"]
fetched_at: "2026-12-01T22:14:28.299738+00:00"
---

# WorldX

## 出来ること

- 一文の指示から仮想世界を生成し、AIキャラクターが自律的に意思決定し、場面と相互作用し、関係や会話を作り、記憶を使って行動する仕組みを提供するとREADMEは説明しています。イベントの注入、キャラクターの記憶や人格の編集、キャラクターとの架空対話、複数の時間線にも対応するとしています。

## 目的・背景

- 事前に筋書きを決めず、AIキャラクターの行動から物語が生まれる仮想世界を構築するプロジェクトです。READMEでは現在Alpha段階とされています。

## 依存関係

- Node.js 22.13以上が前提です。README記載の完全な利用可能範囲は >=22.13 <23 または >=23.4。モデルAPI用のAPIキーが必要で、4つの役割（編成、画像生成、画像審査、シミュレーション）ごとに設定します。

## 実行条件

- READMEの案内では、既存の世界を試す場合はSIMULATION_*の設定を行い、依存関係をインストールしてnpm run devを実行します。新しい世界を生成する場合は4役割すべてのモデル設定を行います。CLIではnpm run create -- "作りたい世界の説明"で生成します。モデル役割ごとにOpenAI互換chat/completions APIを使い、画像生成はGoogle AI Studioのネイティブ画像APIも選べます。

対応言語: READMEは中英双語対応を掲げている。機能別の言語範囲やモデルごとの条件は記載された範囲では確認できない。（出典: https://github.com/YGYOOO/WorldX）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順：git clone https://github.com/YGYOOO/WorldX.git、cd WorldX、cp .env.example .envを実行し、.envにSIMULATION_*の3項目を設定してnpm install、npm run devを実行します。新規世界の生成には4役割分のモデル設定が必要です。

## 変更履歴

- 2026-12-04: 初回登録
